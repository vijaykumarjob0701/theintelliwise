---
title: "Tiny Frame, Big Brain: How Meta Smart Glasses Really Think"
date: 2027-01-01 02:00:00 +0000
tags: [system-design, edge-ai, multimodal-ai, wearables, smart-glasses, llm-inference, privacy]
excerpt: "System design of Meta smart glasses, inside the edge-to-cloud AI pipeline. A step-by-step trace of Meta AI smart glasses, from 'Hey Meta' wake-word detection on Qualcomm AR1 Gen 1 to the smartphone bridge, multimodal cloud LLMs, Neural Band input, latency budgets, and real privacy trade-offs."
card_image: /assets/images/meta-smart-glasses-system-design/01-nine-hop-request-trace.gif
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
.sdd-stats { display:grid; grid-template-columns:repeat(5, minmax(0,1fr)); gap:.5rem; margin:0 0 1.4rem; }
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
</style>

<div class="sdd-head" markdown="1">
<p class="sdd-kicker">System design document · Intelliwise</p>
<h2>System Design of Meta Smart Glasses: Inside the Edge-to-Cloud AI Pipeline</h2>
<dl class="sdd-meta">
<dt>System</dt><dd>Meta AI smart glasses request path</dd>
<dt>Scope</dt><dd>Ray-Ban Meta (Gen 1 and Gen 2), and Meta Ray-Ban Display + Neural Band</dd>
<dt>Status</dt><dd>Published</dd>
<dt>Reading time</dt><dd>About 20 minutes</dd>
<dt>Trace</dt><dd>One request: <em>"Hey Meta, look and tell me what spice this is."</em></dd>
</dl>
<p class="sdd-kicker">Tier legend</p>
<div class="sdd-legend"><span class="sdd-chip sdd-g">Glasses (Edge)</span> <span class="sdd-chip sdd-p">Phone (Bridge)</span> <span class="sdd-chip sdd-c">Cloud (Meta Servers)</span> <span class="sdd-chip sdd-r">Privacy / Risk</span></div>
<p class="sdd-kicker">Contents</p>
<ol class="sdd-toc">
<li><a href="#s1"><span class="n">§1</span>Problem &amp; goals</a></li>
<li><a href="#s2"><span class="n">§2</span>Requirements</a></li>
<li><a href="#s3"><span class="n">§3</span>Constraints &amp; budgets</a></li>
<li><a href="#s4"><span class="n">§4</span>High-level architecture</a></li>
<li><a href="#s5"><span class="n">§5</span>Request lifecycle</a></li>
<li><a href="#s6"><span class="n">§6</span>Deep dives</a></li>
<li><a href="#s7"><span class="n">§7</span>Latency &amp; power</a></li>
<li><a href="#s8"><span class="n">§8</span>Privacy &amp; security</a></li>
<li><a href="#s9"><span class="n">§9</span>Scaling the cloud</a></li>
<li><a href="#s10"><span class="n">§10</span>Trade-offs</a></li>
<li><a href="#s11"><span class="n">§11</span>What I'd design differently</a></li>
<li><a href="#s12"><span class="n">§12</span>References</a></li>
</ol>
</div>

<div class="sdd-stats">
<div class="sdd-stat"><b>12MP</b><span>Camera on Ray-Ban Meta</span><a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Source</a></div>
<div class="sdd-stat"><b>5 mics</b><span>Ray-Ban Meta array. Display has 6.</span><a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">Source</a></div>
<div class="sdd-stat"><b>600x600</b><span>Right-lens display on Meta Ray-Ban Display</span><a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">Source</a></div>
<div class="sdd-stat"><b>2.7 s</b><span>Live Translation latency, down from 5+ seconds</span><a href="https://www.meta.com/blog/live-translation-ai-glasses-deep-dive/" target="_blank" rel="noopener">Source</a></div>
<div class="sdd-stat"><b>~30 min</b><span>Live AI session window in hands-on testing</span><a href="https://www.theverge.com/2025/1/26/24351264/live-ai-ray-ban-meta-smart-glasses-wearables" target="_blank" rel="noopener">Source</a></div>
</div>

<section class="sdd-sec" id="s1">
<div class="sdd-h"><span class="sdd-num">§1</span><h2>Problem &amp; goals</h2></div>
<div class="sdd-body" markdown="1">

Put a 70-billion-parameter vision-language model on a pair of glasses and two things happen immediately. The battery dies in seconds, and the frame gets too hot to sit on your nose and ears.

Smart glasses like **Ray-Ban Meta (Gen 1 and Gen 2)** and **Meta Ray-Ban Display** solve this by splitting the work across three tiers:

1. <span class="sdd-chip sdd-g">Glasses (Edge)</span>: tiny, low-power hardware built into the temple arms. It handles always-on wake-word listening, camera and microphone capture, on-chip image processing, compression, and audio or display output.
2. <span class="sdd-chip sdd-p">Phone (Bridge)</span>: your smartphone running the **Meta AI app**. It provides the 4G/5G or Wi-Fi internet pipe, manages auth tokens, syncs media, and connects to phone apps like WhatsApp, Messenger, Spotify, and Garmin.
3. <span class="sdd-chip sdd-c">Cloud (Meta Servers)</span>: GPU clusters running speech-to-text, multimodal Llama-family models (built on Meta's AnyMAL research), web search or tool calls, and neural text-to-speech.

<div class="sdd-call sdd-call-tip" markdown="1">
<p class="sdd-call-k">Interview tip</p>

Start a wearable AI design by naming the hard limits first: battery, heat, and weight. Then explain why the work is split across glasses, phone, and cloud.

</div>

</div>
</section>

<section class="sdd-sec" id="s2">
<div class="sdd-h"><span class="sdd-num">§2</span><h2>Requirements</h2></div>
<div class="sdd-body" markdown="1">

<div class="sdd-grid2">
<div class="sdd-card" markdown="1">
<h3>Functional</h3>

- Hear *"Hey Meta"* and start a request.
- Capture a photo and the wearer's voice when the question needs vision.
- Answer through open-ear speakers, or as a card on the Display model's right lens.
- Route local phone actions to WhatsApp, Messenger, Spotify, and Garmin.
- Support single snapshots, Live AI, and Live Translation.
- On Display, accept input from the Neural Band as well as voice.

</div>
<div class="sdd-card" markdown="1">
<h3>Non-functional</h3>

- Stay within a small battery, with no fan and a frame people can wear all day.
- Keep a normal spoken answer in the range of a few seconds. Per-hop times in §7 are estimates.
- Show a capture LED, and stop capture if that light is covered.
- Keep working in a reduced way when the phone or the internet is missing.
- Treat bystander privacy as a design requirement, not only a policy note.

</div>
</div>

</div>
</section>

<section class="sdd-sec" id="s3">
<div class="sdd-h"><span class="sdd-num">§3</span><h2>Constraints &amp; back-of-envelope budgets</h2></div>
<div class="sdd-body" markdown="1">

In wearable system design, **physics wins every argument**. You cannot just add a bigger battery or a faster chip without making the glasses uncomfortable to wear.

| Model | Rated Mixed-Use Battery (Glasses) | Charging Case Total | Video / Camera | Weight (Approx.) | Key Hardware Addition |
|---|---|---|---|---|---|
| **Ray-Ban Meta (Gen 1, 2023)** | Up to 4 hours (~154 mAh internal cell) | Up to 36 hours | 12MP photo, 1080p video | ~49 to 51 g | Qualcomm AR1 Gen 1, 5-mic array, 32GB storage |
| **Ray-Ban Meta (Gen 2, Connect 2025)** | Up to 8 hours | Up to 48 hours | 12MP photo, up to 3K 30fps (1080p 60fps) | ~50 g class | Doubled battery life + sharper 3K capture |
| **Meta Ray-Ban Display (Connect 2025)** | Up to 6 hours | Up to 24 hours (case) / 30 hours total | 12MP photo, 3K 30fps, 3x digital zoom | 69 g | 600x600 right-lens monocular HUD, 6-mic array, paired sEMG Neural Band |

Three hard constraints shape every software decision:
- **Battery:** a ~154 mAh cell on Gen 1 holds roughly 0.6 Wh of energy. A modern smartphone battery holds 15 to 20 Wh (about 25x to 30x more). Even with Gen 2's battery jump to 8 hours mixed use, heavy camera + Wi-Fi workloads drain the cell fast.
- **Thermals:** there is no fan and almost no heatsink mass. The temple arms touch the skin above your ears. Sustained chip power above ~1 to 2 watts causes noticeable warmth and thermal throttling.
- **Weight:** normal eyeglasses weigh 25 to 35 g. Standard Ray-Ban Meta frames sit around ~50 g; adding an optical waveguide projector and extra battery pushes Meta Ray-Ban Display to **69 g**. Every extra gram is felt on the bridge of your nose.

<div class="sdd-call sdd-call-estimate" markdown="1">
<p class="sdd-call-k">Estimate, not official</p>

The ~0.6 Wh figure for a ~154 mAh cell, the 15 to 20 Wh phone battery comparison, and the ~1 to 2 watt warmth note are back-of-envelope engineering estimates. They are not published Meta limits.

</div>

</div>
</section>

<section class="sdd-sec" id="s4">
<div class="sdd-h"><span class="sdd-num">§4</span><h2>High-level architecture</h2></div>
<div class="sdd-body" markdown="1">

```mermaid
flowchart TB
  subgraph G["Tier 1: Glasses (Edge)"]
    direction TB
    SH[Always-On Sensing Hub<br/>Micro NPU: Wake Word]
    CAM[12MP Camera + 5/6 Mics<br/>+ IMUs + Privacy LED]
    ISP[Snapdragon AR1 Gen 1<br/>Dual 14-bit Spectra ISP + Codec]
    OUT[Open-Ear Speakers<br/>or 600x600 Right-Lens HUD]
    SH --> CAM --> ISP
  end

  subgraph P["Tier 2: Phone (Bridge)"]
    direction TB
    RAD[BLE 5.3 + Wi-Fi Link]
    APP[Meta AI Companion App<br/>Auth + Packaging + Offline Packs]
    INT[Local App Integrations<br/>WhatsApp, Messenger, Spotify, Garmin]
    RAD --> APP --> INT
  end

  subgraph C["Tier 3: Meta Cloud"]
    direction TB
    ASR[Streaming ASR<br/>Speech-to-Text]
    VLM[Multimodal LLM<br/>AnyMAL / Llama Lineage]
    TOOLS[Web Search & Tool Router]
    TTS[Streaming Neural TTS]
    ASR --> VLM --> TTS
    VLM <--> TOOLS
  end

  ISP <-->|BLE / Wi-Fi| RAD
  APP <-->|TLS over 4G/5G/Wi-Fi| ASR
  TTS -->|Streamed Audio / Text| APP
  RAD --> OUT
```

![Animated 9-checkpoint trace of one multimodal request across Glasses, Phone, and Meta Cloud]({{ '/assets/images/meta-smart-glasses-system-design/01-nine-hop-request-trace.gif' | relative_url }})

| Tier | Hardware / Software | Primary Responsibilities | Why Here? |
|---|---|---|---|
| <span class="sdd-chip sdd-g">Glasses (Edge)</span> | Qualcomm Snapdragon AR1 Gen 1 (Sensing Hub + Kryo CPU + Dual 14-bit Spectra ISPs + Hexagon NPU), 12MP camera, 5 or 6 mics, IMUs, 32GB storage | Always-on wake-word detection, voice beamforming, camera capture, on-chip ISP + JPEG/video compression, privacy LED polling, speaker or HUD output | Must stay near-zero power on standby and compress media *before* touching wireless radios. |
| <span class="sdd-chip sdd-p">Phone (Bridge)</span> | Meta AI companion app (iOS / Android), BLE 5.3, Wi-Fi, 4G/5G modem | Internet gateway, auth/session management, offline translation pack storage, media gallery sync, WhatsApp / Messenger / Spotify / Garmin routing | You already carry a big battery and cellular modem in your pocket. |
| <span class="sdd-chip sdd-c">Cloud (Meta Servers)</span> | GPU inference clusters running ASR, AnyMAL/Llama multimodal LLMs, tool routers, neural TTS | Scene and object understanding, OCR/label reading, live web search, 20 to 31 language cloud translation, conversational Q&A, natural speech synthesis | Large vision-language models need gigabytes of VRAM and tens to hundreds of watts per GPU. |

<div class="sdd-call sdd-call-decision" markdown="1">
<p class="sdd-call-k">Design decision</p>

Keep always-on listening and compression on the glasses. Use the phone as the internet bridge. Send heavy vision and language work to the cloud.

</div>

### Component map: exploded view

The diagram below is drawn for this post. It is not a product photo and not a teardown photo. It shows Ray-Ban Meta (Gen 2) as a simplified front view with both temple arms open, then pulls the main parts apart. The smaller panel shows what Meta Ray-Ban Display adds.

![Exploded view of Ray-Ban Meta Gen 2 smart glasses with labelled components, plus a smaller Meta Ray-Ban Display and Neural Band panel]({{ '/assets/images/meta-smart-glasses-system-design/05-exploded-view-ray-ban-meta.gif' | relative_url }})

<p class="sdd-figcap">Animation: assembled view, then the parts pull apart step by step, ending on the fully labelled exploded view. A still of the last frame is <a href="{{ '/assets/images/meta-smart-glasses-system-design/05-exploded-view-ray-ban-meta.png' | relative_url }}" target="_blank" rel="noopener">here</a>. Illustrative diagram, not to scale. Placements marked (approx.) are not confirmed for Gen 2.</p>

<div class="sdd-tablewrap" markdown="1">

| Part | What it does | Checkpoint it serves | Source |
|---|---|---|---|
| 12MP camera module | Takes the still frame or video. On the wearer's left front corner. | CP2 capture | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Capture LED + light sensor | Tells people nearby that capture is on. The light sensor is used to detect if the LED is covered. Wearer's right front corner. | CP2, and §8 privacy | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a>, <a href="https://ipvm.com/reports/meta-ray-ban-led-bypass-fix-tested" target="_blank" rel="noopener">IPVM</a> |
| 5-mic array | Two mics per temple, plus a fifth near the nose pad. Picks up the wearer's voice. | CP1 wake word, CP2 capture | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Open-ear speakers | One in each temple. Plays the spoken answer. | CP9 return path | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Snapdragon AR1 Gen 1 board + 32GB flash | Main board in the wearer's left temple. Wake-word Sensing Hub, ISP, compression, and storage. | CP1, CP3 | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a>, <a href="https://www.qualcomm.com/products/mobile/snapdragon/xr-vr-ar/snapdragon-ar1-gen-1-platform" target="_blank" rel="noopener">Qualcomm</a> |
| Battery cell | In the wearer's right temple on the 2023 glasses. Gen 2 placement is marked approximate. | Powers CP1 to CP4 and CP9 | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Wi-Fi + Bluetooth radio / antenna | Believed to be in the right temple. Marked approximate. | CP4 radio hop, CP9 return | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a>, <a href="https://www.qualcomm.com/products/mobile/snapdragon/xr-vr-ar/snapdragon-ar1-gen-1-platform" target="_blank" rel="noopener">Qualcomm</a> |
| Touchpad | Capacitive pad on the outer right temple. Tap and swipe controls. | Local controls, not a cloud hop | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Capture button | Top of the right temple, near the hinge. Manual photo and video capture. | CP2 capture | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Charging contacts + 5th mic | On the nose pad, wearer's left side. Charges the glasses in the case. | Not on the request path | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Hinge + front-frame wiring | Wiring through the front frame links the two temples. Marked approximate. The teardown describes front-frame wiring, not a separate named flex cable. | Links left-temple compute to right-temple power and radios | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Charging case | Stores and charges the glasses. | Not on the request path | <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Teardown notes</a> |
| Display: LCoS projector | Micro-projector in the right arm of Meta Ray-Ban Display. | CP9, visual answer | <a href="https://www.theverge.com/news/797442/ifixit-meta-ray-ban-display-smartglasses-teardown-glass" target="_blank" rel="noopener">The Verge on iFixit</a> |
| Display: geometric waveguide | Reflective waveguide in the right lens. Shows the 600x600 image. | CP9, visual answer | <a href="https://www.theverge.com/news/797442/ifixit-meta-ray-ban-display-smartglasses-teardown-glass" target="_blank" rel="noopener">The Verge on iFixit</a>, <a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">Meta</a> |
| Display: 6 microphones | Display uses 6 mics instead of 5. Positions in the diagram are approximate. | CP1, CP2 | <a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">Meta</a> |
| Neural Band | Wristband with sEMG sensors. Reads small muscle signals from finger gestures and sends them over Bluetooth. Sensor positions in the diagram are illustrative. | Input path for Display, instead of voice or touch | <a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">Meta</a> |

</div>


</div>
</section>

<section class="sdd-sec" id="s5">
<div class="sdd-h"><span class="sdd-num">§5</span><h2>Request lifecycle</h2></div>
<div class="sdd-body" markdown="1">

Let us trace what happens from the moment you say *"Hey Meta, look and tell me what spice this is"* until the answer plays in your ears.

### Sequence diagram of the 9 hops

```mermaid
sequenceDiagram
  autonumber
  participant U as Wearer
  participant G as "Glasses AR1 Gen 1"
  participant P as "Phone Meta AI App"
  participant C as "Meta Cloud ASR VLM TTS"

  U->>G: Says "Hey Meta, look and tell me..."
  Note over G: CP1: Sensing Hub (Micro NPU) detects wake word locally
  Note over G: CP2: Privacy LED on, 12MP frame + 5-mic beamforming capture
  Note over G: CP3: Dual Spectra ISP runs denoise + JPEG/audio compression
  G->>P: CP4: Send compressed image + voice stream (BLE / Wi-Fi)
  Note over P: CP5: Attach session/auth context, check local app routes
  P->>C: CP6: Upload audio + JPEG over TLS (4G/5G/Wi-Fi)
  Note over C: CP7: ASR -> Multimodal LLM (AnyMAL/Llama) -> optional web search
  Note over C: CP8: Streaming Neural TTS generates first audio chunks
  C-->>P: Stream TTS audio (+ short text if Display model)
  P-->>G: CP9: Stream audio over Bluetooth to open-ear speakers
  G-->>U: Plays answer (or renders right-lens HUD card on Display)
```

<div class="sdd-steps" markdown="1">

<div class="sdd-step sdd-step-g" markdown="1">
<div class="sdd-step-n">1</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>Wake-word detection</strong> <span class="sdd-chip sdd-g">Glasses</span></p>

- The main CPU on the glasses stays asleep most of the time. Keeping a full application processor awake would kill a tiny wearable battery fast.
- On the <a href="https://www.qualcomm.com/products/mobile/snapdragon/xr-vr-ar/snapdragon-ar1-gen-1-platform" target="_blank" rel="noopener">Qualcomm Snapdragon AR1 Gen 1</a> platform, a dedicated low-power **Sensing Hub** (with an INT8 Micro NPU) runs continuously at milliwatt-level power.
- It listens locally for *"Hey Meta"* in a small rolling audio buffer. Until the wake word fires, normal audio is not streamed to the cloud.
- **Important nuance:** wake-word models are never 100% perfect. Meta's own <a href="https://www.meta.com/legal/ai-glasses/voice-controls-privacy-notice/" target="_blank" rel="noopener">AI Glasses Voice Privacy Notice</a> explicitly notes that **false wakes** (unintentional activations) and certain no-wake-word follow-ups (like saying *"pause music"* while music plays) do trigger voice capture. We cover how long those recordings are stored in the Privacy section below.

</div>
</div>

<div class="sdd-step sdd-step-g" markdown="1">
<div class="sdd-step-n">2</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>Sensor and optical capture</strong> <span class="sdd-chip sdd-g">Glasses</span></p>

- Once the wake word triggers, the Sensing Hub wakes the main **Kryo CPU** and sensor subsystem.
- **Audio capture:** standard Ray-Ban Meta glasses use a **5-microphone array** (including a nose-pad mic that picks up voice vibrations cleanly). **Meta Ray-Ban Display** upgrades this to **6 microphones**. Beamforming algorithms isolate the wearer's voice from street or cafe noise.
- **Camera capture:** because the prompt asks *"look and tell me"*, the **12MP ultrawide camera** snaps a still frame. At the same time, the **privacy capture LED** on the front of the frame lights up.
- **Motion sensors (IMUs):** accelerometers and gyroscopes track head orientation and movement, helping with frame stabilisation and, on Display models, UI stability.

</div>
</div>

<div class="sdd-step sdd-step-g" markdown="1">
<div class="sdd-step-n">3</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>On-glasses processing (clearing up a common myth)</strong> <span class="sdd-chip sdd-g">Glasses</span></p>

- Many casual summaries claim that the glasses dump raw pixels to the phone and the phone does all HDR, stabilisation, and image compression. **That is not how the hardware actually works.**
- Sending an uncompressed 12MP raw frame or raw 3K video over Bluetooth or Wi-Fi would saturate the radio link and drain both batteries.
- The Snapdragon AR1 Gen 1 SoC includes **Dual 14-bit Spectra ISPs** (Image Signal Processors) and hardware codecs directly on the glasses.
- Right on the temple chip, the ISP handles auto-exposure, white balance, noise reduction, HDR/stabilisation for camera capture, and compresses the frame into a compact JPEG (or H.264/HEVC for video) while encoding the voice audio.
- **Design rule here:** compress as early as possible, before data crosses a power-hungry wireless link.

</div>
</div>

<div class="sdd-step sdd-step-p" markdown="1">
<div class="sdd-step-n">4</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>Radio hop to the phone</strong> <span class="sdd-chip sdd-p">Phone</span></p>

- Meta smart glasses do not carry a cellular modem. Adding a 4G/5G radio and SIM antenna inside thin eyewear arms would blow the weight, thermal, and battery budgets.
- Instead, the glasses talk to your phone over two local radios:
  - **Bluetooth Low Energy (BLE 5.3) / Classic Audio:** stays connected for control messages, wake events, voice streams, notifications, and speaker playback.
  - **Wi-Fi (Wi-Fi 6 / Wi-Fi 7 capable on AR1 Gen 1):** spins up on demand when larger payloads need fast transfer, such as syncing 3K video clips, high-res photos, or faster visual transfers.

</div>
</div>

<div class="sdd-step sdd-step-p" markdown="1">
<div class="sdd-step-n">5</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>Smartphone bridge (Meta AI app)</strong> <span class="sdd-chip sdd-p">Phone</span></p>

- The **Meta AI companion app** on iOS or Android acts as the session manager and local router.
- It attaches your authenticated session tokens, device state, and optional location context (when needed for local queries).
- If your command is a **local phone action** rather than a pure visual question, the app routes it directly to connected services on your phone:
  - **WhatsApp and Messenger:** reading out incoming messages or sending voice-dictated replies.
  - **Spotify (and other media apps):** playback control and music queries.
  - **Garmin:** voice-controlled fitness stats and workout updates (rolled out across Oakley Meta and Ray-Ban Meta lines).
- If the request needs visual reasoning or world knowledge, the app forwards the compressed image and audio stream to Meta's cloud API.

</div>
</div>

<div class="sdd-step sdd-step-p" markdown="1">
<div class="sdd-step-n">6</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>Cloud upload over TLS</strong> <span class="sdd-chip sdd-p">Phone</span></p>

- Your phone's cellular (4G/5G) or Wi-Fi modem handles the wide-area upload over encrypted TLS.
- To keep latency low, audio is streamed as you finish speaking rather than waiting for a huge monolithic upload. The compressed JPEG frame is small (typically tens to a couple of hundred kilobytes after resize/compression), so it uploads quickly even on average mobile data.

</div>
</div>

<div class="sdd-step sdd-step-c" markdown="1">
<div class="sdd-step-n">7</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>Cloud ASR, multimodal LLM, and tool routing</strong> <span class="sdd-chip sdd-c">Cloud</span></p>

- **ASR (Automatic Speech Recognition):** converts your voice stream into text (and detects end-of-speech).
- **Multimodal LLM (AnyMAL / Llama lineage):** as Meta engineers explained in their <a href="https://engineering.fb.com/2025/03/04/virtual-reality/building-multimodal-ai-for-ray-ban-meta-glasses/" target="_blank" rel="noopener">March 2025 Engineering at Meta podcast</a> and <a href="https://www.metacareers.com/employee-stories/from-research-to-product-multimodal-ai-in-ray-ban-meta-glasses/" target="_blank" rel="noopener">research-to-product story</a>, the glasses' multimodal AI grew out of <a href="https://arxiv.org/abs/2309.16058" target="_blank" rel="noopener">AnyMAL (Any-Modality Augmented Language Model)</a>.
- How AnyMAL works in plain English:
  - Separate pre-trained encoders turn images, video frames, audio, or IMU sensor signals into vector embeddings.
  - A lightweight **aligner (projection) module** maps those embeddings into the exact same token space as a Llama-family LLM.
  - The LLM then reasons over both your text prompt and the visual tokens in one unified pass.
- **Tool and search router:** if you ask about a landmark's opening hours today or live sports scores, the model triggers a web search tool before writing the final answer. Because the answer will be spoken aloud, the system prompt pushes the model toward **short, direct replies** (1 to 3 sentences) instead of long essay paragraphs.

</div>
</div>

<div class="sdd-step sdd-step-c" markdown="1">
<div class="sdd-step-n">8</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>Streaming neural TTS</strong> <span class="sdd-chip sdd-c">Cloud</span></p>

- As soon as the LLM generates the first clause of the answer, a **streaming neural Text-to-Speech (TTS)** service starts converting text into audio chunks.
- Waiting for the entire LLM response and the entire TTS file before sending byte 1 would easily add 1 to 2 seconds of dead silence. Streaming cuts the perceived wait time sharply.

</div>
</div>

<div class="sdd-step sdd-step-g" markdown="1">
<div class="sdd-step-n">9</div>
<div class="sdd-step-body" markdown="1">
<p class="sdd-step-title"><strong>Return path to the wearer</strong> <span class="sdd-chip sdd-g">Glasses</span></p>

- The cloud streams TTS audio chunks back to the Meta AI app on your phone, which relays them over Bluetooth audio to the **open-ear directional speakers** built into the temple arms.
- Directional acoustics aim sound down toward your ear canal so nearby people hear very little at normal volume, while your ears stay open to traffic and conversation.
- On **Meta Ray-Ban Display**, the answer can also appear silently as a short visual card or caption on the **right-lens 600x600 in-lens display**, so you do not have to listen to a spoken reply in a quiet meeting.

---

</div>
</div>

</div>

</div>
</section>

<section class="sdd-sec" id="s6">
<div class="sdd-h"><span class="sdd-num">§6</span><h2>Deep dives: offline, Live AI, translation, Display + Neural Band</h2></div>
<div class="sdd-body" markdown="1">

Not every interaction uses the same pipeline. Here is how the four major modes behave under the hood.

![Four interaction pipelines: Single Snapshot, Live AI, Live Translation, and Display plus Neural Band]({{ '/assets/images/meta-smart-glasses-system-design/03-snapshot-vs-live-ai-vs-display.gif' | relative_url }})

### 1. Offline and degraded modes
What happens when your phone has no signal, or you leave your phone behind?
- **No phone nearby:** the glasses still work as a standalone camera. You can press the capture button (or use basic local voice commands) to save photos and video to the **32GB onboard flash storage** and sync later. Multimodal AI Q&A does not work.
- **Phone connected, no internet:** cloud multimodal Q&A, web search, and cloud translation fail cleanly. However, **offline Live Translation** still works for up to **6 pre-downloaded language packs** (English, Spanish, French, Italian, Portuguese, and German), and local media playback/controls keep working.

### 2. Single snapshot vs Live AI (continuous video)
- **Single Snapshot Q&A** is bursty. The camera wakes for a fraction of a second, encodes one JPEG, sends it, and goes back to sleep. Battery impact is modest.
- **Live AI** (*"Hey Meta, start Live AI"*) flips the system into a continuous session. The camera samples video frames repeatedly and keeps the microphone open so the model maintains rolling visual context as you walk around a kitchen or grocery aisle.
- **The engineering cost is steep:** in <a href="https://www.theverge.com/2025/1/26/24351264/live-ai-ray-ban-meta-smart-glasses-wearables" target="_blank" rel="noopener">The Verge's hands-on testing of Live AI</a>, sessions ran in **roughly 30-minute windows** before draining the battery. The reviewer also noted a real conversational design bug: with an open mic, Live AI struggled to separate the wearer talking to the glasses from a family member speaking nearby, leading it to hallucinate actions it had not actually seen.

### 3. Live Translation
- Live Translation runs two distinct paths:
  - **Offline path (6 languages):** downloaded language packs run speech translation locally between the glasses and phone without needing cellular data.
  - **Cloud path (20 to 31 languages depending on rollout):** streams speech to Meta's servers and returns translated audio to your open-ear speakers (and live captions on the Display model), while the other person can read a transcript on your phone screen.
- Meta reported cutting end-to-end translation latency from over 5 seconds down to **2.7 seconds** by tightening streaming ASR and TTS chunking.
- One more detail from <a href="https://www.meta.com/blog/live-translation-ai-glasses-deep-dive/" target="_blank" rel="noopener">Meta's Live Translation deep dive</a>: for this feature, the team says the translation is processed **entirely on the glasses**, and people can download language packs ahead of time so it works in airplane mode. So the offline path does not need the cloud at all.

### 4. Meta Ray-Ban Display + Meta Neural Band (Connect 2025)
Unveiled in Meta's <a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">September 2025 Connect announcement</a>, **Meta Ray-Ban Display** changes both the **output** and **input** sides of the pipeline:
- **In-lens output:** a **600x600 full-color monocular display** embedded in the right lens, with a **20-degree field of view**, **90Hz refresh** (30Hz for static cards), and up to **5,000 nits** peak brightness so text stays readable outdoors. It stays off until summoned so it does not block normal vision.
- **sEMG input (Meta Neural Band):** talking to your glasses in a quiet office or crowded train feels awkward. The paired wristband (IPX7 water-resistant, up to **18 hours** of battery) uses **surface electromyography (sEMG)** to read tiny electrical signals sent from your brain to your wrist muscles when you make subtle finger pinches, swipes, or taps.
- **Input data path:** wrist muscle signal -> on-band sEMG DSP + lightweight gesture classifier -> low-latency Bluetooth event -> glasses UI controller -> updates the right-lens HUD without touching your face or saying a word.

</div>
</section>

<section class="sdd-sec" id="s7">
<div class="sdd-h"><span class="sdd-num">§7</span><h2>Latency &amp; power</h2></div>
<div class="sdd-body" markdown="1">

When you ask a voice assistant a question, anything over 3 to 4 seconds feels sluggish. Meta has publicly shared that its engineering team cut **Live Translation** latency from over 5 seconds down to **2.7 seconds**. Meta does not publish an official millisecond breakdown for every hop of a general multimodal Q&A request, so the table below shows **engineering estimates** for a typical 2.5 to 3.5 second turn on a good 4G/5G connection:

| Hop | Tier | Estimated Latency | What Can Make It Worse |
|---|---|---|---|
| 1. Wake-word trigger + frame snap + on-chip ISP/JPEG | <span class="sdd-chip sdd-g">Glasses</span> | ~200 to 300 ms *(estimate)* | Low-light exposure, cold camera wake from deep sleep |
| 2. Glasses to Phone transfer (BLE / Wi-Fi) | <span class="sdd-chip sdd-p">Phone</span> | ~150 to 250 ms *(estimate)* | Radio interference in crowded places, Wi-Fi spin-up delay |
| 3. Phone to Meta Cloud upload (TLS) | <span class="sdd-chip sdd-p">Phone</span> | ~250 to 500 ms *(estimate)* | Weak cellular signal, elevator/subway handoffs, packet loss |
| 4. Cloud ASR + Vision Encode + LLM first tokens (+ tools) | <span class="sdd-chip sdd-c">Cloud</span> | ~1,000 to 1,800 ms *(estimate)* | Web search tool calls add another 500 to 1,000+ ms |
| 5. Streaming TTS first chunk + return audio to speakers | <span class="sdd-chip sdd-c">Cloud</span> -> <span class="sdd-chip sdd-g">Glasses</span> | ~400 to 600 ms *(estimate)* | Bluetooth audio buffer underruns or retries |
| **Total Time-to-First-Audio** | **End to End** | **~2.0 to 3.5 s *(estimate)*** | **Can exceed 5 s on poor mobile data or multi-step tool calls** |

![Estimated per-hop latency budget vs battery runtime across mixed use and Live AI]({{ '/assets/images/meta-smart-glasses-system-design/02-latency-and-power-budget.gif' | relative_url }})

<div class="sdd-call sdd-call-estimate" markdown="1">
<p class="sdd-call-k">Estimate, not official</p>

Meta published the 2.7 second Live Translation figure. The per-hop millisecond ranges in the table are engineering estimates for a typical turn, not an official breakdown.

</div>

</div>
</section>

<section class="sdd-sec" id="s8">
<div class="sdd-h"><span class="sdd-num">§8</span><h2>Privacy &amp; security threat model</h2></div>
<div class="sdd-body" markdown="1">

For wearable cameras, privacy is not a legal footnote. It is a first-class **system design requirement**. Looking closely at independent testing and Meta's own policies reveals three areas where marketing claims and reality differ.

![Privacy and security controls vs real-world gaps across LED tampering, policy defaults, retention, and bystanders]({{ '/assets/images/meta-smart-glasses-system-design/04-privacy-led-and-data-lifecycle.gif' | relative_url }})

### 1. The recording LED: why "cannot be bypassed" is misleading
A common claim online is that the glasses' recording LED is impossible to bypass. **Independent testing showed that was not true.**
- Security researchers at <a href="https://ipvm.com/reports/meta-ray-ban-led-bypass-fix-tested" target="_blank" rel="noopener">IPVM</a> and reporters at <a href="https://www.theverge.com/gadgets/962514/meta-privacy-light-tampering-smart-glasses-update" target="_blank" rel="noopener">The Verge</a> documented that tape/cover bypasses and hardware mods worked for roughly **18 months** across two earlier firmware patches (including mandatory update v26.0 in July 2026).
- In **firmware v128** (tested by IPVM in September 2026), Meta shifted from one-time start checks to **active runtime polling** of the light sensor next to the LED. If someone covers the LED mid-recording, the glasses now halt capture within **about 5 seconds**.
- That is a meaningful engineering fix, but honest system design notes the remaining limits: a ~5-second window still captures a clip, hardware-level physical mods still exist, and a tiny white LED on a glossy frame is very easy to miss in bright outdoor sunlight.

### 2. The April 2025 privacy policy change and data retention
- In April 2025, as reported by <a href="https://www.theverge.com/news/658602/meta-ray-ban-privacy-policy-ai-training-voice-recordings" target="_blank" rel="noopener">The Verge</a>, Meta updated its Ray-Ban Meta settings so that **Meta AI with camera is enabled by default** whenever *"Hey Meta"* is turned on, and removed the toggle that let users keep *"Hey Meta"* while opting out of cloud voice recording storage.
- According to Meta's <a href="https://www.meta.com/legal/ai-glasses/voice-controls-privacy-notice/" target="_blank" rel="noopener">AI Glasses Voice Privacy Notice</a>:
  - Voice recordings and transcripts of Meta AI interactions are stored for **up to 1 year** by default to improve Meta's products and train speech/AI models, including review by **trained human reviewers**.
  - Unintentional **false wakes** are still stored initially, then deleted within **90 days** of detection.
  - Users can manually delete recordings and transcripts inside the Meta AI app, or disable *"Hey Meta"* completely.

### 3. The bystander problem
- When someone holds up a smartphone, everyone in the room immediately knows a camera is pointed at them.
- Smart glasses deliberately look like ordinary Ray-Ban frames. That makes the wearer comfortable, but it removes social notice for everyone else in offices, gyms, clinics, and public transit.
- From a systems perspective, this is an **asymmetric consent problem**: the hardware optimizes for the wearer's convenience, while the person being recorded has no reliable way to tell whether the frame is a normal pair of sunglasses or an active camera.

### Threat model

| Threat | Mitigation in the product | Remaining gap |
|---|---|---|
| Covering the capture LED to record quietly | Firmware v128 polls the light sensor next to the LED and halts capture within about 5 seconds if it is covered. | A ~5-second window can still capture a clip. Hardware mods still exist. A tiny white LED is easy to miss in sunlight. |
| False wake recording | False wakes are stored initially, then deleted within 90 days of detection. | A false wake still captures audio before it is deleted. |
| Long retention of voice data | Users can delete recordings in the Meta AI app, or turn off *"Hey Meta"*. | Recordings and transcripts are stored up to 1 year by default, and may be reviewed by trained human reviewers. |
| Bystanders cannot tell the glasses are recording | Capture LED on the front corner. | The frames look like ordinary glasses, so the person being recorded may not notice. |



<div class="sdd-call sdd-call-risk" markdown="1">
<p class="sdd-call-k">Risk</p>

Do not describe the recording LED as impossible to bypass. Independent testing found bypasses for about 18 months, and the later runtime check still leaves a short window.

</div>

</div>
</section>

<section class="sdd-sec" id="s9">
<div class="sdd-h"><span class="sdd-num">§9</span><h2>Scaling the cloud</h2></div>
<div class="sdd-body" markdown="1">

Serving millions of smart glasses is a much harder inference problem than serving a text chatbot:

- **Vision tokens explode prefill cost:** a single high-resolution image turns into hundreds (or over a thousand) visual tokens before the LLM even reads your 8-word question. For Live AI video sessions, sampling even 1 frame per second across 30 minutes produces 1,800 frames, so the backend must aggressively downsample, drop near-duplicate frames, and summarize older context instead of keeping every raw frame in the KV cache. (For a deeper look at why context memory grows so fast, see <a href="https://blogs.theintelliwise.com/posts/kv-cache-sticky-notes/" target="_blank" rel="noopener">KV Cache Explained With Sticky Notes</a>.)
- **Tiered model routing saves GPUs:** saying *"Hey Meta, pause Spotify"* or *"What time is it?"* should never hit a massive multimodal LLM. A fast intent classifier routes simple commands to lightweight local or small-model handlers and reserves heavy vision-language GPUs only for visual or complex reasoning prompts. (See <a href="https://blogs.theintelliwise.com/posts/llm-inference-myths/" target="_blank" rel="noopener">LLM Inference Myths</a> for why routing and batching matter so much at scale.)
- **End-to-end streaming pipeline:** to stay near ~2 to 3 seconds, the cloud cannot run ASR -> LLM -> TTS as three blocking batch jobs. It pipelines streaming ASR (overlapping speech end-detection), parallel image encoding while the user is still talking, token-by-token LLM generation, and streaming TTS audio chunks.
- **Spiky traffic and graceful degradation:** commuter hours and live events create sharp traffic spikes. Under heavy load, the cloud can drop image resolution slightly, cap response length, or fall back to a faster smaller vision-language model so latency does not spike past 5 seconds.

</div>
</section>

<section class="sdd-sec" id="s10">
<div class="sdd-h"><span class="sdd-num">§10</span><h2>Trade-offs / alternatives considered</h2></div>
<div class="sdd-body" markdown="1">

<div class="sdd-adr">
<div class="sdd-adr-card" markdown="1">
<p><span class="k">Decision</span></p>

**Split the system into glasses, phone, and cloud.**

<p><span class="k">Why</span></p>

A large vision-language model cannot sit on the glasses. The battery and heat budget are too small. The phone already has a modem and a much bigger battery.

<p><span class="k">Cost</span></p>

The request depends on the phone link and, for most AI answers, on the internet.

</div>
<div class="sdd-adr-card" markdown="1">
<p><span class="k">Decision</span></p>

**Do image processing and compression on the glasses, not on the phone.**

<p><span class="k">Why</span></p>

The AR1 Gen 1 chip has dual 14-bit Spectra ISPs. Compressing before the wireless hop saves radio time and battery.

<p><span class="k">Cost</span></p>

The glasses SoC has to do more work, within the same thermal limit.

</div>
<div class="sdd-adr-card" markdown="1">
<p><span class="k">Decision</span></p>

**Do not put a cellular modem in the glasses.**

<p><span class="k">Why</span></p>

A 4G/5G radio and antenna would hurt weight, heat, and battery.

<p><span class="k">Cost</span></p>

Without the phone nearby, multimodal AI Q&amp;A does not work. The glasses can still save photos and video to 32GB storage.

</div>
<div class="sdd-adr-card" markdown="1">
<p><span class="k">Decision</span></p>

**Stream TTS instead of waiting for the full answer.**

<p><span class="k">Why</span></p>

Waiting for the full LLM response and the full audio file would add dead silence.

<p><span class="k">Cost</span></p>

The pipeline is more complex, and Bluetooth buffer problems can still delay playback.

</div>
</div>

</div>
</section>

<section class="sdd-sec" id="s11">
<div class="sdd-h"><span class="sdd-num">§11</span><h2>What I'd design differently</h2></div>
<div class="sdd-body" markdown="1">

If an interviewer asked me, *"You are designing v2 of an edge-to-cloud AI glasses architecture. What trade-offs would you change?"*, here are the four concrete changes I would propose:

| Area | Current Trade-Off | What I Would Design Differently |
|---|---|---|
| <span class="sdd-chip sdd-r">1. Privacy & Bystander Trust</span> | Tiny white LED + 5-second firmware tamper halt; voice recordings stored 1 year by default. | Wire the LED **in hardware series** with the camera sensor power rail (so cutting the LED cuts power to the camera), make the indicator ring clearly visible outdoors, and make cloud retention **opt-in** with an instant zero-retention toggle. |
| <span class="sdd-chip sdd-p">2. Smarter Phone Tier</span> | Phone mostly acts as a network pipe and app router. | Run a **compact 1B to 3B vision/intent model on the phone's NPU** to handle simple OCR, basic object labels, and command routing locally. That cuts cloud GPU cost, lowers latency on weak 4G, and keeps private photos off the cloud. |
| <span class="sdd-chip sdd-g">3. Adaptive Live AI</span> | Continuous frame streaming drains battery in ~30 minutes and confuses bystanders' voices. | Gate video upload using **IMU motion + scene-change detection** on the glasses (only send a new frame when the head turns or the scene actually changes), and combine bone-conduction mic gating with voice-print verification so nearby voices do not hijack the session. |
| <span class="sdd-chip sdd-c">4. Offline-First Fallback</span> | Lose internet and almost all AI features stop. | Cache the user's frequent intents, contacts, and small on-phone models so basic Q&A, translation, and note-taking degrade smoothly instead of failing outright in subways or flights. |

<div class="sdd-call sdd-call-tip" markdown="1">
<p class="sdd-call-k">Interview tip</p>

A good answer names the current trade-off, the change, and the cost of that change. Privacy, phone-side models, adaptive Live AI, and offline fallback are four places to do that.

</div>

</div>
</section>

<section class="sdd-sec" id="s12">
<div class="sdd-h"><span class="sdd-num">§12</span><h2>References</h2></div>
<div class="sdd-body" markdown="1">

- <a href="https://engineering.fb.com/2025/03/04/virtual-reality/building-multimodal-ai-for-ray-ban-meta-glasses/" target="_blank" rel="noopener">Building multimodal AI for Ray-Ban Meta glasses</a>, Engineering at Meta (4 March 2025).
- <a href="https://www.metacareers.com/employee-stories/from-research-to-product-multimodal-ai-in-ray-ban-meta-glasses/" target="_blank" rel="noopener">From research to product: Multimodal AI in Ray-Ban Meta glasses</a>, Meta Careers (1 April 2025).
- <a href="https://arxiv.org/abs/2309.16058" target="_blank" rel="noopener">AnyMAL: An Efficient and Scalable Any-Modality Augmented Language Model</a>, Moon et al., Meta (arXiv:2309.16058 / EMNLP 2024 Industry Track).
- <a href="https://www.qualcomm.com/products/mobile/snapdragon/xr-vr-ar/snapdragon-ar1-gen-1-platform" target="_blank" rel="noopener">Snapdragon AR1 Gen 1 Platform</a>, Qualcomm.
- <a href="https://about.fb.com/news/2025/09/meta-ray-ban-display-ai-glasses-emg-wristband/" target="_blank" rel="noopener">Meta Ray-Ban Display: AI Glasses With an EMG Wristband</a>, Meta Newsroom (September 2025).
- <a href="https://www.meta.com/legal/ai-glasses/voice-controls-privacy-notice/" target="_blank" rel="noopener">AI Glasses Voice Privacy Notice</a>, Meta.
- <a href="https://www.theverge.com/news/658602/meta-ray-ban-privacy-policy-ai-training-voice-recordings" target="_blank" rel="noopener">Meta tightens privacy policy around Ray-Ban glasses to boost AI training</a>, The Verge (April 2025).
- <a href="https://www.theverge.com/2025/1/26/24351264/live-ai-ray-ban-meta-smart-glasses-wearables" target="_blank" rel="noopener">Live AI on Meta's smart glasses is a solution looking for a problem</a>, The Verge (26 January 2025).
- <a href="https://ipvm.com/reports/meta-ray-ban-led-bypass-fix-tested" target="_blank" rel="noopener">Meta Finally Closes Covert Surveillance Bypass On Smart Glasses (Tested)</a>, IPVM (September 2026).
- <a href="https://www.theverge.com/gadgets/962514/meta-privacy-light-tampering-smart-glasses-update" target="_blank" rel="noopener">Meta's glasses will turn off the camera if you tamper with the privacy light</a>, The Verge (7 July 2026).
- Related Intelliwise posts: <a href="https://blogs.theintelliwise.com/posts/llm-inference-myths/" target="_blank" rel="noopener">LLM Inference Myths</a> and <a href="https://blogs.theintelliwise.com/posts/kv-cache-sticky-notes/" target="_blank" rel="noopener">KV Cache Explained With Sticky Notes</a>.
- <a href="https://institutionofelectronics.ac.uk/ray-ban-metas-ai-glasses-a-transparency-enabled-pseudo-teardown-analysis/" target="_blank" rel="noopener">Ray-Ban Meta's AI glasses: A transparency-enabled pseudo-teardown analysis</a>, Brian Dipert (EDN, republished by the Institution of Electronics, June 2025). Used for component placement.
- <a href="https://www.theverge.com/news/797442/ifixit-meta-ray-ban-display-smartglasses-teardown-glass" target="_blank" rel="noopener">iFixit teardown of Meta Ray-Ban Display</a>, The Verge. Used for the LCoS projector and geometric waveguide.
- <a href="https://www.meta.com/blog/live-translation-ai-glasses-deep-dive/" target="_blank" rel="noopener">Live Translation on AI glasses: a deep dive</a>, Meta.

</div>
</section>

</div>
