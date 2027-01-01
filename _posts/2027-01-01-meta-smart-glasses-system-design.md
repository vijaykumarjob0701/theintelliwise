---
title: "Tiny Frame, Big Brain: How Meta Smart Glasses Really Think"
date: 2027-01-01 02:00:00 +0000
tags: [system-design, edge-ai, multimodal-ai, wearables, smart-glasses, llm-inference, privacy]
excerpt: "The software behind a Meta smart glasses request: on-device services, messages between the glasses, phone, and cloud, streaming answers, and failure handling."
card_image: /assets/images/meta-smart-glasses-system-design/06-software-request-flow.gif
permalink: /posts/meta-smart-glasses-system-design/
---

<div class="sdd" markdown="1">

<style>
.sdd { --g-bg:#dbeafe; --g-ink:#1e40af; --p-bg:#ccfbf1; --p-ink:#0f766e; --c-bg:#ede9fe; --c-ink:#6d28d9; --r-bg:#fee2e2; --r-ink:#b91c1c; --s-bg:#e2e8f0; --s-ink:#475569; }
.sdd-chip { display:inline-block; font-weight:600; font-size:.82em; padding:1px 7px; border-radius:4px; line-height:1.5; white-space:nowrap; }
.sdd-g { background:var(--g-bg); color:var(--g-ink); }
.sdd-p { background:var(--p-bg); color:var(--p-ink); }
.sdd-c { background:var(--c-bg); color:var(--c-ink); }
.sdd-r { background:var(--r-bg); color:var(--r-ink); }
.sdd-head { border:1px solid var(--rule); border-top:4px solid #1e40af; border-radius:12px; background:var(--bg-elev); padding:1rem 1.1rem 1.1rem; margin:0 0 1rem; }
.sdd-kicker { font-family:var(--mono); font-size:.74rem; letter-spacing:.08em; text-transform:uppercase; color:var(--ink-muted); margin:0 0 .35rem; }
.sdd-head h2 { margin:.1rem 0 .6rem; font-size:1.35rem; line-height:1.25; }
.sdd-meta { display:grid; grid-template-columns: 8.5rem 1fr; gap:.25rem .7rem; font-size:.92rem; margin:.4rem 0 .8rem; }
.sdd-meta dt { color:var(--ink-muted); font-family:var(--mono); font-size:.78rem; text-transform:uppercase; letter-spacing:.04em; padding-top:.15rem; }
.sdd-meta dd { margin:0; }
.sdd-legend { display:flex; flex-wrap:wrap; gap:.35rem; margin:.2rem 0 .8rem; }
.sdd-toc { margin:.4rem 0 0; padding:0; list-style:none; display:grid; grid-template-columns:1fr 1fr; gap:.15rem .8rem; }
.sdd-toc a { text-decoration:none; }
.sdd-toc .n { font-family:var(--mono); color:var(--ink-muted); margin-right:.35rem; }
.sdd-stats { display:grid; grid-template-columns:repeat(4, minmax(0,1fr)); gap:.5rem; margin:0 0 1.4rem; }
.sdd-stat { border:1px solid var(--rule); border-radius:10px; background:var(--bg-elev); padding:.55rem .6rem .6rem; min-width:0; }
.sdd-stat b { display:block; font-size:1.15rem; line-height:1.2; }
.sdd-stat span { display:block; font-size:.78rem; color:var(--ink-muted); margin-top:.15rem; }
.sdd-stat a { font-size:.72rem; }
.sdd-sec { margin:1.8rem 0 0; }
.sdd-h { display:flex; align-items:baseline; gap:.65rem; border-left:4px solid #1e40af; background:var(--bg-band); padding:.45rem .75rem; border-radius:0 8px 8px 0; }
.sdd-h h2 { margin:0; font-size:1.15rem; line-height:1.3; }
.sdd-num { font-family:var(--mono); font-weight:700; color:#1e40af; white-space:nowrap; }
.sdd-body { padding:.7rem .15rem 0; }
.sdd-grid2 { display:grid; grid-template-columns:1fr 1fr; gap:.7rem; margin:.6rem 0; }
.sdd-card { border:1px solid var(--rule); border-radius:10px; background:var(--bg-elev); padding:.7rem .8rem; }
.sdd-card h3 { margin:0 0 .35rem; font-size:.98rem; }
.sdd-card ul { margin:.2rem 0 0; padding-left:1.1rem; }
.sdd-steps { position:relative; margin:.8rem 0 1rem; }
.sdd-step { display:grid; grid-template-columns:2.2rem 1fr; gap:.55rem; margin:0 0 .7rem; }
.sdd-step-n { width:2.1rem; height:2.1rem; border-radius:50%; display:flex; align-items:center; justify-content:center; font-weight:700; font-family:var(--mono); border:2px solid currentColor; background:var(--bg-elev); }
.sdd-step-g .sdd-step-n { color:#1e40af; background:#dbeafe; }
.sdd-step-p .sdd-step-n { color:#0f766e; background:#ccfbf1; }
.sdd-step-c .sdd-step-n { color:#6d28d9; background:#ede9fe; }
.sdd-step-body { border:1px solid var(--rule); border-left:4px solid #94a3b8; border-radius:10px; background:var(--bg-elev); padding:.55rem .75rem .2rem; min-width:0; }
.sdd-step-g .sdd-step-body { border-left-color:#1e40af; }
.sdd-step-p .sdd-step-body { border-left-color:#0f766e; }
.sdd-step-c .sdd-step-body { border-left-color:#6d28d9; }
.sdd-step-title { margin:.1rem 0 .35rem; }
.sdd-call { border:1px solid var(--rule); border-radius:10px; padding:.55rem .8rem .15rem; margin:.8rem 0; background:var(--bg-elev); }
.sdd-call-k { font-family:var(--mono); font-size:.74rem; letter-spacing:.06em; text-transform:uppercase; font-weight:700; margin:0 0 .25rem; }
.sdd-call-decision { border-left:4px solid #0f766e; }
.sdd-call-decision .sdd-call-k { color:#0f766e; }
.sdd-call-estimate { border-left:4px solid #6d28d9; }
.sdd-call-estimate .sdd-call-k { color:#6d28d9; }
.sdd-call-risk { border-left:4px solid #b91c1c; background:#fff7f7; }
.sdd-call-risk .sdd-call-k { color:#b91c1c; }
.sdd-call-tip { border-left:4px solid #1e40af; }
.sdd-call-tip .sdd-call-k { color:#1e40af; }
.sdd-adr { display:grid; gap:.6rem; margin:.6rem 0; }
.sdd-adr-card { border:1px solid var(--rule); border-radius:10px; background:var(--bg-elev); padding:.65rem .8rem; }
.sdd-adr-card p { margin:.15rem 0; }
.sdd-adr-card .k { font-family:var(--mono); font-size:.72rem; text-transform:uppercase; letter-spacing:.05em; color:var(--ink-muted); }
.sdd-figcap { font-size:.86rem; color:var(--ink-muted); margin:.2rem 0 .8rem; }
.sdd-tablewrap { overflow-x:auto; }
@media (max-width: 700px) {
  .sdd-stats { grid-template-columns:repeat(2, minmax(0,1fr)); }
  .sdd-toc { grid-template-columns:1fr; }
  .sdd-grid2 { grid-template-columns:1fr; }
  .sdd-meta { grid-template-columns:1fr; gap:.05rem; }
  .sdd-meta dd { margin-bottom:.35rem; }
}
@media (prefers-color-scheme: dark) {
  .sdd-num, .sdd-call-tip .sdd-call-k { color:#93c5fd; }
  .sdd-h { border-left-color:#93c5fd; }
  .sdd-head { border-top-color:#93c5fd; }
  .sdd-call-risk { background:#2a2224; }
  .sdd-call-decision .sdd-call-k { color:#5eead4; }
  .sdd-call-estimate .sdd-call-k { color:#c4b5fd; }
}
.sdd-body img { display:block; width:100%; max-width:640px; height:auto; margin:.8rem auto; }
.sdd pre, .sdd .highlighter-rouge { max-width:100%; }
.sdd pre { white-space:pre-wrap; overflow-wrap:anywhere; }
.sdd code { overflow-wrap:normal; }
.sdd .mermaid svg { margin-inline:auto; }
@media (max-width:700px) { .sdd table:has(code) { font-size:.82rem; } .sdd table:has(code) td, .sdd table:has(code) th { padding:.4rem .3rem; } }
.sdd table { display:block; max-width:100%; overflow-x:auto; }
@media (max-width:700px) { .sdd #s7 .mermaid svg { width:600px; max-width:none; } }
.sdd-scroll-note { display:none; }
@media (max-width:700px) { .sdd-scroll-note { display:block; } }
</style>

<div class="sdd-head" markdown="1">
<p class="sdd-kicker">System design document · Intelliwise</p>
<h2>System Design of Meta Smart Glasses: Inside the Edge-to-Cloud AI Pipeline</h2>
<dl class="sdd-meta">
<dt>System</dt><dd>Meta AI smart glasses request path</dd>
<dt>Scope</dt><dd>Ray-Ban Meta (Gen 1 and Gen 2), and Meta Ray-Ban Display + Neural Band</dd>
<dt>Status</dt><dd>Published</dd>
<dt>Reading time</dt><dd>About 13 minutes</dd>
<dt>Trace</dt><dd>One request: <em>"Hey Meta, look and tell me what spice this is."</em></dd>
</dl>
<p class="sdd-kicker">Tier legend</p>
<div class="sdd-legend"><span class="sdd-chip sdd-g">Glasses (Edge)</span> <span class="sdd-chip sdd-p">Phone (Bridge)</span> <span class="sdd-chip sdd-c">Cloud (Meta Servers)</span> <span class="sdd-chip sdd-r">Privacy / Risk</span></div>
<p class="sdd-kicker">Contents</p>
<ol class="sdd-toc">
<li><a href="#s1"><span class="n">§1</span>The problem</a></li>
<li><a href="#s2"><span class="n">§2</span>Software components</a></li>
<li><a href="#s3"><span class="n">§3</span>Software on the glasses</a></li>
<li><a href="#s4"><span class="n">§4</span>Phone app and messages</a></li>
<li><a href="#s5"><span class="n">§5</span>State and session handling</a></li>
<li><a href="#s6"><span class="n">§6</span>Streaming the answer</a></li>
<li><a href="#s7"><span class="n">§7</span>Model routing and caching</a></li>
<li><a href="#s8"><span class="n">§8</span>Different kinds of sessions</a></li>
<li><a href="#s9"><span class="n">§9</span>Retries, timeouts and offline fallbacks</a></li>
<li><a href="#s10"><span class="n">§10</span>Privacy and stored data</a></li>
<li><a href="#s11"><span class="n">§11</span>Scaling and monitoring</a></li>
<li><a href="#s12"><span class="n">§12</span>Trade-offs</a></li>
<li><a href="#s13"><span class="n">§13</span>What I'd change</a></li>
<li><a href="#s14"><span class="n">§14</span>Key takeaways</a></li>
<li><a href="#s15"><span class="n">§15</span>References</a></li>
</ol>
</div>

<div class="sdd-stats">
<div class="sdd-stat"><b>3 tiers</b><span>Glasses, phone, and cloud share one request</span></div>
<div class="sdd-stat"><b>Sessions</b><span>Each question gets its own turn</span></div>
<div class="sdd-stat"><b>Streaming</b><span>Services pass on data in small chunks</span></div>
<div class="sdd-stat"><b>Cancellation</b><span>A stopped turn must stop everywhere</span></div>
</div>

<section class="sdd-sec" id="s1">
<div class="sdd-h"><span class="sdd-num">§1</span><h2>The problem</h2></div>
<div class="sdd-body" markdown="1">

You say, *"Hey Meta, look and tell me what spice this is."* A few seconds later, a voice answers.

The glasses have a small battery and little room for heat, so the heavy AI models run in the cloud. The phone connects the glasses to the internet. This post follows that one request through the software in all three places.

<div class="sdd-call sdd-call-decision" markdown="1">
<p class="sdd-call-k">What is public</p>

Meta publishes some details about these features, but not the full service design. Where I describe how a design like this could work, treat it as my proposal.

</div>

</div>
</section>

<section class="sdd-sec" id="s2">
<div class="sdd-h"><span class="sdd-num">§2</span><h2>Software components</h2></div>
<div class="sdd-body" markdown="1">

A design like this would split the work into these components:

| Component | Tier | Responsibility |
|---|---|---|
| Wake-word detector and local commands | <span class="sdd-chip sdd-g">Glasses</span> | Start a request, or finish a simple command without the cloud |
| Capture and encode service | <span class="sdd-chip sdd-g">Glasses</span> | Collect audio and images, and send only allowed captures |
| Session managers | All three | Track the current turn, and stop work when the user cancels |
| Gateway and integrations | <span class="sdd-chip sdd-p">Phone</span> | Check the login, connect to the cloud, and call phone apps |
| Model router | <span class="sdd-chip sdd-c">Cloud</span> | Choose which model should answer |
| Speech and answer services | <span class="sdd-chip sdd-c">Cloud</span> | Turn speech into text, write the answer, and turn it back into speech |

![Proposed software flow for one request through the glasses, phone, and cloud]({{ '/assets/images/meta-smart-glasses-system-design/06-software-request-flow.gif' | relative_url }})

</div>
</section>

<section class="sdd-sec" id="s3">
<div class="sdd-h"><span class="sdd-num">§3</span><h2>Software on the glasses</h2></div>
<div class="sdd-body" markdown="1">

### Wake-word pipeline

Meta's <a href="https://www.meta.com/legal/ai-glasses/voice-controls-privacy-notice/" target="_blank" rel="noopener">voice privacy notice</a> says the assistant starts when it detects a wake word such as *"Hey Meta"*. Some commands, like *"pause music"*, can work without the wake word. Holding the touchpad can also start a request, if that option is set.

A design like this would keep a short ring buffer in memory. New audio keeps replacing old audio while a small detector listens for the wake word.

- On detection, the detector sends a start event to the session manager.
- The session manager adds the latest audio, so the first words of the question are not lost.
- It then starts a new turn and encodes the voice in small chunks.

Detection can be wrong. If Meta later detects a false wake, it deletes that recording within 90 days of detection.

### Capture and encode service

- **Audio:** start sending chunks while the user is still speaking.
- **Image:** take a still photo for a visual question, shrink it to the size the model needs, and compress it.
- **Handoff:** tag both with the same turn ID, so the cloud can join them.

Sending compressed data saves radio time, which also saves battery.

### LED state check

On second-generation glasses, Meta says the camera is disabled if the capture light is blocked. <a href="https://about.fb.com/news/2026/07/metas-ai-glasses-your-questions-answered/" target="_blank" rel="noopener">Meta's privacy FAQ</a> also describes newer checks for a light that was physically changed or destroyed.

In my design, only the capture service could use the camera, and it would check the light state at three points:

1. Before starting a capture.
2. Repeatedly during a recording or a live stream.
3. Before releasing an encoded image to the network queue.

If the light is blocked, or its state is unknown, the service would stop capture and discard unsent frames. It would also tell the session manager to cancel that visual input. Failing closed is important here: an unknown state must never allow a photo to leave.

### Local command handling

Basic actions such as saving a photo still work without the phone. Meta's <a href="https://www.meta.com/blog/live-translation-ai-glasses-deep-dive/" target="_blank" rel="noopener">Live Translation write-up</a> also describes offline translation that runs entirely on the glasses, using language packs downloaded earlier.

A small local command matcher could handle commands like saving a photo or stopping playback. If it recognises the command, it runs it and closes the turn. If not, it forwards the request to the phone.

### Talking to the phone

The session manager on the glasses would open a link to the paired phone and send versioned messages. Each message would carry a session ID, a turn ID, and a sequence number.

- The phone confirms which chunks it received.
- The glasses keep unconfirmed chunks in a small memory buffer.
- If the buffer fills up, the glasses pause capture or cancel the turn, instead of using more and more memory.

</div>
</section>

<section class="sdd-sec" id="s4">
<div class="sdd-h"><span class="sdd-num">§4</span><h2>Phone app and messages</h2></div>
<div class="sdd-body" markdown="1">

In my proposed design, the Meta AI app on the phone would:

- Accept messages only from the paired glasses, and reject messages with an unsupported protocol version.
- Use an encrypted TLS connection to the cloud.
- Relay audio and images without waiting for the whole request to arrive.
- Add location only when the question needs it.
- Pass action requests to connected apps, after asking the user to confirm actions such as sending a message.

### Messages between tiers
The formats below are **illustrative**. They are not Meta's actual API.

| Direction | Message | Contents |
|---|---|---|
| <span class="sdd-chip sdd-g">Glasses</span> to <span class="sdd-chip sdd-p">phone</span> | <code>turn.start</code> | Protocol version, session ID, turn ID, input mode |
| <span class="sdd-chip sdd-g">Glasses</span> to <span class="sdd-chip sdd-p">phone</span> | <code>audio.chunk</code>, <code>image.chunk</code> | Turn ID, sequence number, encoding, media data |
| <span class="sdd-chip sdd-p">Phone</span> to <span class="sdd-chip sdd-c">cloud</span> | <code>turn.start</code> plus media | The same turn, with user login and allowed context |
| <span class="sdd-chip sdd-c">Cloud</span> to <span class="sdd-chip sdd-p">phone</span> | <code>answer.audio</code>, <code>answer.card</code> | Turn ID, sequence number, spoken audio or display text |
| <span class="sdd-chip sdd-c">Cloud</span> to <span class="sdd-chip sdd-p">phone</span> | <code>action.request</code> | Action name and parameters for a phone app |
| Any direction | <code>turn.cancel</code>, <code>turn.end</code> | The turn to stop or close, and a reason |

Illustrative message from the phone to the cloud:

```json
{
  "version": 1,
  "type": "turn.start",
  "session_id": "s-101",
  "turn_id": "t-3",
  "mode": "snapshot",
  "locale": "en-IN",
  "outputs": ["audio", "card"],
  "inputs": {
    "audio": "opus",
    "image": "jpeg"
  },
  "trace_id": "trace-204"
}
```

In this example, the glasses send the same message without <code>locale</code>, <code>outputs</code>, and <code>trace_id</code>. The phone adds those fields and puts the login token in the connection headers. Audio and images travel as separate binary chunks.

If the glasses support only audio, the phone lists only <code>audio</code> in <code>outputs</code>. The cloud can then use the same services for both kinds of glasses.

</div>
</section>

<section class="sdd-sec" id="s5">
<div class="sdd-h"><span class="sdd-num">§5</span><h2>State and session handling</h2></div>
<div class="sdd-body" markdown="1">

You might ask what the spice is, then ask, *"Can I use it in tea?"* A session would hold the whole conversation, and each question would be one turn.

```mermaid
stateDiagram-v2
  FollowUp: Wait for follow-up
  [*] --> Idle
  Idle --> Listening: Start
  Listening --> Thinking: Input ends
  Thinking --> Speaking: First output
  Speaking --> FollowUp: Output ends
  FollowUp --> Listening: New question
  FollowUp --> Idle: Timeout
```

Cancellation or an error would return any active state to Idle.

| State data | Where I would keep it | How long |
|---|---|---|
| Current turn and playback buffers | <span class="sdd-chip sdd-g">Glasses</span> and <span class="sdd-chip sdd-p">phone</span> memory | Until the turn ends or is cancelled |
| Delivery progress | <span class="sdd-chip sdd-p">Phone</span> memory | Until the cloud confirms delivery |
| Short conversation context | <span class="sdd-chip sdd-c">Cloud</span> session store | Until a short idle timeout |

### Cancelling a turn

Meta allows commands such as *"stop"* or *"cancel"* during a response. In my design:

- The glasses would stop playback at once and clear their audio buffer.
- The phone would send the cancel message to the cloud.
- The cloud would stop model and speech generation for that turn.
- If the cancel message is lost, the glasses would still ignore any late chunks from the old turn ID.

If a message was already sent to someone, cancelling cannot undo it.

</div>
</section>

<section class="sdd-sec" id="s6">
<div class="sdd-h"><span class="sdd-num">§6</span><h2>Streaming the answer</h2></div>
<div class="sdd-body" markdown="1">

Streaming means each service starts its work before the previous service has finished everything. Meta describes this for offline Live Translation: the glasses understand, translate, and generate speech a few words at a time.

For a cloud question, I would use these stages:

- **Speech to text:** automatic speech recognition (ASR) turns incoming audio into partial text. It also detects when the user has stopped speaking.
- **Language model:** a large language model (LLM), here one that also accepts images, reads the final text and the image together. It produces the answer as small pieces of text called tokens.
- **Text to speech:** the text-to-speech (TTS) service waits for the first complete phrase or sentence, then turns it into audio. It keeps doing this while the model writes the rest.

![Proposed streaming pipeline from speech recognition to language model and speech output, followed by cancellation]({{ '/assets/images/meta-smart-glasses-system-design/07-streaming-answer-pipeline.gif' | relative_url }})

### Rules between stages

- **Use partial transcripts carefully.** They can change as more audio arrives. The cloud could use them to prepare a request, but should wait for the final transcript before running an action.
- **Wait for the image only when needed.** If the visual question's image is late, the model waits for that image or returns an error. It should not guess from the audio alone.
- **Keep queues small.** If the phone or glasses cannot accept more audio, they tell the previous service to slow down. This is called backpressure.
- **Buffer a little before playing.** The glasses could hold a short amount of audio to cover small network delays, then play chunks in sequence.

Meta describes the research behind this multimodal work, including <a href="https://arxiv.org/abs/2309.16058" target="_blank" rel="noopener">AnyMAL</a>, in <a href="https://engineering.fb.com/2025/03/04/virtual-reality/building-multimodal-ai-for-ray-ban-meta-glasses/" target="_blank" rel="noopener">Engineering at Meta</a>.

If the user asks for current information, such as opening hours, the model can call a tool like web search. The answer should be short, usually one to three sentences, because the user has to listen to it.

</div>
</section>

<section class="sdd-sec" id="s7">
<div class="sdd-h"><span class="sdd-num">§7</span><h2>Model routing and caching</h2></div>
<div class="sdd-body" markdown="1">

Not every question needs the largest model. A cloud router would decide after it has the transcript:

```mermaid
flowchart TD
  T[Final transcript] --> R{What kind of request?}
  R -->|App command| A[Phone app action]
  R -->|Needs an image| V[Vision-language model]
  R -->|Simple text question| S[Small text model]
  R -->|Complex text question| L[Larger text model]
  S -->|Needs more help| L
  classDef glasses fill:#dbeafe,color:#1e40af,stroke:#2563eb
  classDef phone fill:#ccfbf1,color:#0f766e,stroke:#0d9488
  classDef cloud fill:#ede9fe,color:#6d28d9,stroke:#7c3aed
  class A phone
  class T,R,V,S,L cloud
```

<p class="sdd-figcap sdd-scroll-note">Scroll sideways to see the full diagram.</p>

Pausing Spotify, for example, does not need a vision model. The router can also check how busy each service is. If a smaller model is unsure, it can pass the question to a larger one.

### What to cache

| Data | Proposed cache rule |
|---|---|
| Language packs | Download ahead of time and keep on the glasses for offline use |
| Repeated public data, such as a translation of a common phrase | Keep for a limited time, with the language as part of the key |
| Image data already processed in the current session | Keep briefly in memory, so a follow-up about the same photo does not process it again |
| Model context from earlier turns | Reuse the model's key-value (KV) cache, which stores earlier calculations |

I would not cache personal answers across users. Any cache tied to a user needs the user ID in its key, an expiry time, and deletion when the user deletes the related data. Search results that change often, such as opening hours or traffic, need a short expiry or no cache. See <a href="https://blogs.theintelliwise.com/posts/kv-cache-sticky-notes/" target="_blank" rel="noopener">KV Cache Explained With Sticky Notes</a> for more on KV caches.

</div>
</section>

<section class="sdd-sec" id="s8">
<div class="sdd-h"><span class="sdd-num">§8</span><h2>Different kinds of sessions</h2></div>
<div class="sdd-body" markdown="1">

The same services can support longer sessions by changing how input arrives.

| Mode | Input | Software behaviour |
|---|---|---|
| Snapshot | One question and one image | Close the turn after the answer |
| Live AI | A continuing stream of audio and sampled frames | Keep the session open across several turns |
| Live Translation | Spoken sentences or phrases | Run locally or in the cloud, depending on the language and connection |
| Display and Neural Band | Voice or gesture events | Use one session for both inputs |

- **Live AI:** The Verge's <a href="https://www.theverge.com/2025/1/26/24351264/live-ai-ray-ban-meta-smart-glasses-wearables" target="_blank" rel="noopener">hands-on test</a> found that Live AI could confuse the wearer's voice with another person's, and sometimes described actions it had not seen. A live session could send a frame only when the scene changes. If the network is slow, it should drop old frames, because a recent view is more useful than an old one.
- **Live Translation:** cloud translation supports more languages than the offline packs. The router could choose the local model when the user is offline and the needed language pack is installed.
- **Display:** <a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">Meta Ray-Ban Display</a> can return audio or a short card. <a href="https://www.meta.com/en-gb/help/ai-glasses/764536076119235/" target="_blank" rel="noopener">Meta Neural Band</a> turns gestures such as swipes and taps into controls. The software could treat those controls as input events, and use the same session manager as voice.

</div>
</section>

<section class="sdd-sec" id="s9">
<div class="sdd-h"><span class="sdd-num">§9</span><h2>Retries, timeouts and offline fallbacks</h2></div>
<div class="sdd-body" markdown="1">

Mobile networks drop often. Most of these glasses have no screen, so a failed request should quickly play a short message.

These times are **illustrative** settings I would start with, not Meta's values.

| Problem | Proposed response |
|---|---|
| A chunk is not confirmed within 1 second | Resend only the missing chunks, with the same turn ID and sequence number |
| The internet connection drops before any answer | Reconnect once after a short random delay, and resend the same turn |
| The cloud has not returned first audio within 6 seconds | Stop the turn and play a short saved message asking the user to try again |
| Web search takes more than 2 seconds | Answer without the search result, and say that current information is missing |
| The connection drops during playback | Do not start a new answer over the old one. End the turn and let the user retry |

The phone should limit the whole request with one deadline, so several retries cannot add up to a long wait.

### Avoid doing an action twice

Retries can deliver the same message more than once. The cloud would remember recent turn IDs and return the existing result for a duplicate. This is called idempotency.

For actions such as sending a message, the phone would store the action ID before running it. If the phone cannot tell whether the message was sent, it should ask the user instead of sending it again.

### When there is no connection

- **No phone nearby:** the user can still save photos on the glasses and use local commands. AI questions about photos cannot run.
- **Phone connected, no internet:** the phone can still handle some local app actions, depending on the app. Offline translation works if its language pack is installed.
- **Old requests:** an AI question should expire instead of waiting in a queue. Answering it minutes later, after the user has moved on, would be confusing.

</div>
</section>

<section class="sdd-sec" id="s10">
<div class="sdd-h"><span class="sdd-num">§10</span><h2>Privacy and stored data</h2></div>
<div class="sdd-body" markdown="1">

Media for an AI answer is personal, and it can include people who did not agree to be recorded. I would keep those images separate from the user's gallery and give each copy an expiry time.

- Send only the audio, image, and context needed for the current request.
- Check on the cloud side that the session belongs to the signed-in user.
- Keep service logs free of photos, audio, and transcripts.
- Delete temporary files and cached data when the user deletes a conversation.

Meta's current voice privacy notice says voice recordings and transcripts are otherwise stored for up to one year to improve its products, and trained reviewers may review them. Users can delete recordings and transcripts in the Meta AI app. For glasses users, the capture light still cannot guarantee that every person nearby notices the camera.

</div>
</section>

<section class="sdd-sec" id="s11">
<div class="sdd-h"><span class="sdd-num">§11</span><h2>Scaling and monitoring</h2></div>
<div class="sdd-body" markdown="1">

### Handling many sessions

- Keep the cloud gateway separate from the session store. Any gateway can then accept a reconnecting phone and load the session.
- Scale speech services and model services separately, based on queue length and time to first output.
- Limit how many active sessions one user can open.
- When the cloud is busy, delay new continuous streams or send smaller images before every request starts to slow down.

Images are costly because one image becomes many tokens for the model. Live sessions add many frames, so the service should summarise older conversation context and discard frames it no longer needs.

### Monitoring

Meta notes in its Live Translation write-up that on-device processing gives the team less logging information. A design like this would collect a small set of events:

| Signal | What it tells us |
|---|---|
| Time to first audio, split by glasses, phone, and cloud | Which part is making the user wait |
| Gaps or pauses during playback | Whether chunks arrive too slowly |
| Retries, timeouts, and cancellations | Whether failures come from the network or from a service |
| Model choice, queue length, and cache hits | Where cloud capacity is going |
| Blocked captures and false wakes | Whether privacy checks and wake-word detection need attention |

The trace ID from §4 would join events from all three tiers. Offline devices could send small counts later, without sending the content of the conversation.

</div>
</section>

<section class="sdd-sec" id="s12">
<div class="sdd-h"><span class="sdd-num">§12</span><h2>Trade-offs</h2></div>
<div class="sdd-body" markdown="1">

<div class="sdd-adr">
<div class="sdd-adr-card" markdown="1">
<p><span class="k">Decision</span></p>

**Stream data instead of sending complete files.**

<p><span class="k">Cost</span></p>

The user hears the answer sooner, but the services must handle ordering, buffering, and cancellation.

</div>
<div class="sdd-adr-card" markdown="1">
<p><span class="k">Decision</span></p>

**Keep conversation state only for a short time.**

<p><span class="k">Cost</span></p>

Less personal data stays stored, but a later follow-up may lose context.

</div>
<div class="sdd-adr-card" markdown="1">
<p><span class="k">Decision</span></p>

**Route simple questions to smaller models.**

<p><span class="k">Cost</span></p>

This saves capacity, but a wrong routing choice can delay the answer or reduce its quality.

</div>
</div>

</div>
</section>

<section class="sdd-sec" id="s13">
<div class="sdd-h"><span class="sdd-num">§13</span><h2>What I'd change</h2></div>
<div class="sdd-body" markdown="1">

| Area | What I'd change |
|---|---|
| <span class="sdd-chip sdd-r">Privacy</span> | Make long cloud storage opt-in for Meta AI voice data, and show the user which session data is stored |
| <span class="sdd-chip sdd-p">Phone</span> | Add a small phone model for simple commands, so more requests work offline |
| <span class="sdd-chip sdd-g">Live AI</span> | Check that the incoming voice is the wearer's before starting a new turn |
| <span class="sdd-chip sdd-c">Cloud</span> | Give each app integration a clear list of allowed actions and required confirmations |

</div>
</section>

<section class="sdd-sec" id="s14">
<div class="sdd-h"><span class="sdd-num">§14</span><h2>Key takeaways</h2></div>
<div class="sdd-body" markdown="1">

The main software job is to keep one turn consistent across three places. Each tier needs to know which turn is active, which data it may send, and when to stop.

</div>
</section>

<section class="sdd-sec" id="s15">
<div class="sdd-h"><span class="sdd-num">§15</span><h2>References</h2></div>
<div class="sdd-body" markdown="1">

- <a href="https://engineering.fb.com/2025/03/04/virtual-reality/building-multimodal-ai-for-ray-ban-meta-glasses/" target="_blank" rel="noopener">Building multimodal AI for Ray-Ban Meta glasses</a>, Engineering at Meta (4 March 2025).
- <a href="https://arxiv.org/abs/2309.16058" target="_blank" rel="noopener">AnyMAL: An Efficient and Scalable Any-Modality Augmented Language Model</a>, Moon et al., Meta.
- <a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">Meta Ray-Ban Display: AI Glasses With an EMG Wristband</a>, Meta Newsroom (September 2025).
- <a href="https://www.meta.com/legal/ai-glasses/voice-controls-privacy-notice/" target="_blank" rel="noopener">AI Glasses Voice Privacy Notice</a>, Meta.
- <a href="https://www.theverge.com/2025/1/26/24351264/live-ai-ray-ban-meta-smart-glasses-wearables" target="_blank" rel="noopener">Live AI on Meta's smart glasses is a solution looking for a problem</a>, The Verge (26 January 2025).
- <a href="https://www.meta.com/blog/live-translation-ai-glasses-deep-dive/" target="_blank" rel="noopener">Live Translation on AI glasses: a deep dive</a>, Meta.
- <a href="https://about.fb.com/news/2026/07/metas-ai-glasses-your-questions-answered/" target="_blank" rel="noopener">Meta's AI Glasses: Your Questions Answered</a>, Meta Newsroom (7 July 2026).
- <a href="https://www.meta.com/en-gb/help/ai-glasses/764536076119235/" target="_blank" rel="noopener">How to use Meta Neural Band</a>, Meta Help Centre.
- Related Intelliwise post: <a href="https://blogs.theintelliwise.com/posts/kv-cache-sticky-notes/" target="_blank" rel="noopener">KV Cache Explained With Sticky Notes</a>.

</div>
</section>

</div>
