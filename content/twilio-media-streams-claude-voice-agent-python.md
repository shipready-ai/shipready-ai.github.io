---
title: Connect Claude to a phone call with Twilio Media Streams (Python)
description: Put a Claude voice agent on a real phone number. Twilio webhook with signature check, TwiML to open a Media Stream, a FastAPI WebSocket for the call audio, speech to text and back, interruptions and transfers, step by step.
kit: receptionist
date: 2026-12-10
tools: elevenlabs
---

A Claude agent that books appointments in a chat window is half of a voice agent. The other half is the phone line: a real number, live audio in both directions, a caller who interrupts, and a call that sometimes needs to go to a person.

This guide connects a Claude agent to phone calls with **Twilio Media Streams** in Python and FastAPI. Twilio sends the caller's audio to your server over a WebSocket, and plays back whatever audio you send. Everything in between is yours: speech to text, Claude, and text to speech.

The conversation part (tools, free time slots, bookings) is in the companion guide [How to build an AI phone receptionist with Claude](/guides/build-ai-phone-receptionist-claude/). The free code for that brain is on GitHub: [ai-phone-receptionist-claude](https://github.com/{{owner}}/ai-phone-receptionist-claude).

## How a call flows

1. Someone calls your Twilio number. Twilio sends an HTTP POST to your **voice webhook**.
2. Your server checks Twilio's signature and answers with **TwiML** that says "connect this call to my WebSocket".
3. Twilio opens the WebSocket and streams the caller's audio as small JSON messages: 8 kHz mu-law, base64 encoded.
4. You pass that audio to a **streaming speech recogniser**. When the caller pauses, you send their words to Claude.
5. Claude's reply streams back. You turn each **sentence** into speech as soon as it is complete, and send the audio back on the same WebSocket.
6. If the caller starts talking over the agent, you tell Twilio to **clear** the audio it hasn't played yet.

## Media Streams or ConversationRelay?

Twilio offers two ways to do this:

- **ConversationRelay** does speech to text and text to speech for you, and your WebSocket only sees text. Quicker to start with, and you choose from the voices and recognisers Twilio supports.
- **Media Streams** (this guide) gives you the raw audio. More code, but you pick any speech provider, control the timing of every sentence, and can measure and tune each part of the delay.

Both work with Claude. If you want full control of the voice and the cost per minute, use Media Streams.

## Step 1: a number and a public address

1. Create a Twilio account and buy a number with **Voice** capability. A trial account works for a first test, but callers hear a trial message first and only numbers you verified can call in.
2. Twilio must reach your server over the internet. On a laptop, use a tunnel:

```bash
uvicorn main:app --port 8000
cloudflared tunnel --url http://localhost:8000     # or: ngrok http 8000
```

3. In the Twilio console, open your number, and under **Voice Configuration** set **A call comes in** to **Webhook**, `https://YOUR-TUNNEL/twilio/voice`, **HTTP POST**.

Put the same address in your settings as `PUBLIC_URL`. The next step needs it to match exactly.

## Step 2: check Twilio's signature

Your webhook URL is public. Without a check, anyone could start "calls" and run up your Claude and speech bills. Twilio signs every webhook with your **Auth Token**: an HMAC-SHA1 of the full URL followed by every POST field, sorted by name.

```python
import base64, hashlib, hmac

def valid_signature(auth_token: str, url: str, params: dict[str, str], signature: str) -> bool:
    payload = url + "".join(f"{k}{params[k]}" for k in sorted(params))
    digest = hmac.new(auth_token.encode(), payload.encode(), hashlib.sha1).digest()
    return hmac.compare_digest(base64.b64encode(digest).decode(), signature or "")
```

Use the address **Twilio called**, not the one your server sees behind a tunnel or proxy (that one is usually `http://localhost:8000/...`). That is why `PUBLIC_URL` is a setting. Most "bad signature" errors are an `http` vs `https` mismatch, a trailing slash, or an old tunnel address.

The official `twilio` Python package has a `RequestValidator` that does the same. The function above avoids one dependency.

## Step 3: answer with TwiML that opens a stream

```python
from urllib.parse import parse_qsl
from xml.sax.saxutils import quoteattr
from fastapi import FastAPI, Header, HTTPException, Request, Response

app = FastAPI()

@app.post("/twilio/voice")
async def twilio_voice(request: Request, x_twilio_signature: str = Header(default="")):
    params = dict(parse_qsl((await request.body()).decode()))
    if not valid_signature(AUTH_TOKEN, f"{PUBLIC_URL}/twilio/voice", params, x_twilio_signature):
        raise HTTPException(403, "Bad signature")
    call_sid = params["CallSid"]
    stream_url = PUBLIC_URL.replace("https://", "wss://") + "/twilio/stream"
    twiml = (
        '<?xml version="1.0" encoding="UTF-8"?><Response><Connect>'
        f"<Stream url={quoteattr(stream_url)}>"
        f'<Parameter name="from" value={quoteattr(params.get("From", ""))}/>'
        f'<Parameter name="t" value={quoteattr(sign(call_sid))}/>'
        "</Stream></Connect><Hangup/></Response>"
    )
    return Response(twiml, media_type="text/xml")
```

Three details:

- `<Connect><Stream>` makes the stream **bidirectional**: you can send audio back. (`<Start><Stream>` only forks a copy of the audio to you.)
- The WebSocket address is public too, so the webhook passes a **token** as a `<Parameter>`. `sign()` is an HMAC of the call SID with a secret only your server knows. The WebSocket handler checks it before it spends anything.
- `<Hangup/>` after `<Connect>` runs when your server closes the stream. Closing the WebSocket is how the agent hangs up.

This is also the place to say no: if today's budget is used up, or one number has called ten times this hour, answer with a short `<Say>` message (or a `<Dial>` to the owner) instead of opening a stream.

## Step 4: receive the call audio

Twilio sends JSON text messages on the WebSocket. The ones you need:

| `event` | What it carries |
|---|---|
| `connected` | The socket is open. Nothing to do. |
| `start` | `start.streamSid`, `start.callSid` and your `start.customParameters` |
| `media` | `media.payload`: base64 audio, 8 kHz mu-law, about 20 ms per message |
| `mark` | A marker you sent has finished playing |
| `stop` | The call ended |

```python
import base64, json
from fastapi import WebSocket, WebSocketDisconnect

@app.websocket("/twilio/stream")
async def twilio_stream(ws: WebSocket):
    await ws.accept()
    call = None
    try:
        while True:
            msg = json.loads(await ws.receive_text())
            event = msg.get("event")
            if event == "start":
                start = msg["start"]
                if start["customParameters"].get("t") != sign(start["callSid"]):
                    await ws.close(code=1008)          # not a call our webhook started
                    return
                call = Call(ws, start["streamSid"], start["callSid"])
                await call.begin()                      # open speech to text, say the greeting
            elif event == "media" and call:
                await call.listener.send(base64.b64decode(msg["media"]["payload"]))
            elif event == "stop":
                break
    except WebSocketDisconnect:
        pass
    finally:
        if call:
            await call.end()                            # close speech to text, save the transcript
```

For speech to text, use a **streaming** recogniser that accepts mu-law at 8000 Hz directly, so you never convert audio. Deepgram's live API, for example, takes `encoding=mulaw&sample_rate=8000` and sends back interim words, final words, and an event when the caller starts speaking. When it reports the end of the caller's turn, hand the text to Claude.

## Step 5: speak sentence by sentence

Waiting for Claude's whole reply, then turning it all into speech, adds seconds of silence. Instead, stream Claude's reply, cut it into sentences as they arrive, and speak each one as soon as it is complete:

```python
async with claude.messages.stream(model=MODEL, max_tokens=400, system=SYSTEM,
                                  tools=TOOLS, messages=history) as stream:
    async for text in stream.text_stream:
        for sentence in splitter.feed(text):            # "Sure. " -> ["Sure."]
            await speak(sentence)
```

The splitter only cuts at `.`, `!` or `?` followed by a space, so "3.30 pm" and "Dr. Lee" stay whole. Tell Claude in the system prompt that it is on a phone call: short sentences, one question at a time, no lists, no markdown, times and prices written the way people say them.

Ask your text-to-speech provider for **mu-law at 8000 Hz with no file header**, the format Twilio plays. Deepgram Aura (`encoding=mulaw&sample_rate=8000&container=none`) and ElevenLabs (`ulaw_8000`) can both return it. Then send it back in chunks:

```python
async def play(self, audio: bytes):
    for i in range(0, len(audio), 3200):               # 0.4 s per message
        await self.ws.send_text(json.dumps({
            "event": "media",
            "streamSid": self.stream_sid,
            "media": {"payload": base64.b64encode(audio[i:i + 3200]).decode()},
        }))
```

Twilio queues the audio and plays it in order. A WAV header in the payload plays as a click, so make sure there is none.

## Step 6: let the caller interrupt

People talk over voice agents all the time: "No, Tuesday!". When your recogniser says the caller started speaking while the agent is talking:

1. Cancel the task that is streaming Claude's reply and generating speech.
2. Tell Twilio to drop the audio it has not played yet:

```python
await ws.send_text(json.dumps({"event": "clear", "streamSid": stream_sid}))
```

3. Tell Claude. Put a short note in front of the caller's next words, such as "(The caller started talking while you were speaking, so they may not have heard all of your last reply.)". Otherwise Claude assumes the caller heard everything.
4. If the reply was cut while a tool call was waiting for its result, add a `tool_result` for it (for example "Not done: the caller interrupted"). The Messages API rejects a history where a `tool_use` block has no result.

To know what was played, track how much audio you sent (8000 bytes is one second of mu-law), or send a `mark` message after each sentence and wait for Twilio to echo it back.

## Step 7: transfers and hanging up

Give Claude a `transfer_to_owner` tool for urgent calls or "can I talk to a person?". When it fires, let the current sentence finish, then update the live call through Twilio's REST API with new TwiML:

```python
import httpx

async def transfer(call_sid: str, number: str):
    url = f"https://api.twilio.com/2010-04-01/Accounts/{ACCOUNT_SID}/Calls/{call_sid}.json"
    async with httpx.AsyncClient(auth=(ACCOUNT_SID, AUTH_TOKEN)) as client:
        res = await client.post(url, data={"Twiml": f"<Response><Dial>{number}</Dial></Response>"})
        res.raise_for_status()
```

Replacing the TwiML ends the stream and rings the owner. To hang up, close the WebSocket and the `<Hangup/>` from step 3 runs.

## What else a production line needs

- **Limits that protect your bill**: a maximum call length, a daily budget, calls per number per hour, and a cap on calls at the same time.
- **A record of every call**: transcript, outcome, and the cost of Claude, speech and Twilio minutes, so you can quote a price per minute to a client.
- **Timing per reply** (caller stopped speaking to first audio out). It is the number to watch when callers say the agent feels slow.
- **HTTPS with WebSockets passed through** your proxy, and a check that runs after each deploy.
- **The business's existing number**: forward missed or after-hours calls to the Twilio number, or port the number later.

## Get the full kit

The **[AI Phone Receptionist Kit]({{kit_url}})** ({{kit_price}}) is all of this built: Twilio Media Streams with signature and stream token checks, Deepgram live speech to text and Aura voices, sentence-by-sentence replies, interruptions, transfers to the owner, booking texts, Google Calendar, a dashboard with live calls, transcripts, bookings, messages and costs, a test-call page that works in the browser before you buy a number, budget and abuse limits, Docker, and a one-command AWS deploy. A step-by-step Twilio setup guide is included.

Or start with the [free version on GitHub](https://github.com/{{owner}}/ai-phone-receptionist-claude), which is the text-only brain from the companion guide.
