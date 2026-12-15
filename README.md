<p align="center">
  <img src="media/demos/hero-notch.webp" alt="Motchi resting beside a MacBook notch with softly glowing status lights and connected agent pills" width="840">
</p>

<h1 align="center">Motchi Hub</h1>

<p align="center">
  <strong>One calm companion for all your AI agents.</strong><br>
  On your desktop. On your phone. Without trapping you in another giant cockpit.
</p>

<p align="center">
  <a href="#on-your-desktop">Desktop</a> ·
  <a href="#on-your-phone">Phone</a> ·
  <a href="#supported-agents">Supported Agents</a> ·
  <a href="#download">Download</a> ·
  <a href="https://github.com/101samuelai-ops/Motchi">Source Code</a>
</p>

Your AI agents already work on your computer. Motchi Hub keeps them coordinated in one quiet place: see remaining credits at your screen edge, hand off tasks between agents with Paper Planes, and stay in the loop from your phone when you step away.

---

## On your desktop

### Quiet at your screen edge · Live credits at a glance

Switch between **Notch Mode** and draggable **Simple Mode** in Display Settings. Motchi sleeps quietly along any screen edge while you focus, and stands up with a session-bound bubble only when an agent asks a question.

<p align="center">
  <img src="media/demos/desktop-simple-mode.webp" alt="Motchi Hub Display Settings switching from Notch Mode to Simple Mode, dragging Simple Mode along screen edges, and Motchi opening a question bubble" width="840"><br>
  <sub>Display Settings: switch Notch → Simple Mode, drag to any screen edge, and answer right from the bubble</sub>
</p>

- **Live credit rings:** See remaining quota for Codex, Claude, Copilot &amp; Gemini right on the edge strip.
- **Draggable Simple Mode:** Tuck Motchi into your MacBook notch, or drag the compact strip to the top, left, or right edge.
- **One-tap replies:** Answer an agent's question directly from Motchi's bubble — bound to the exact session with zero tab switching.

### Paper Plane handoffs · Let your agents pass work directly

Stop copy-pasting prompts across six terminal windows. Fold a **Paper Plane** to route a task or follow-up from one agent directly to another, with explicit delivery receipts.

<p align="center">
  <img src="media/demos/desktop-paper-plane.webp" alt="Paper Plane handoff flying from one AI agent to another inside Motchi Hub" width="840"><br>
  <sub>Editable Paper Plane handoffs between connected agents with verified receipts</sub>
</p>

- **Exact targeting:** Messages route to the exact project, chat, and run — never silently substituted.
- **Honest delivery:** If a route is unavailable, Motchi leaves the plane unsent and tells you which chat needs to check in.

### One group chat &amp; Orchestra roles

Track checklists and agent updates in one calm conversation, and assign **Planner**, **Builder**, **Reviewer**, and **Verifier** roles across the agents you already use.

<p align="center">
  <img src="media/demos/desktop-group-chat.webp" alt="Motchi Hub group chat with live progress checklists" width="415">
  <img src="media/demos/desktop-orchestra.webp" alt="Motchi Hub Orchestra role assignments" width="415"><br>
  <sub>Live group chat &amp; progress checklists · Specialized Orchestra roles across your agents</sub>
</p>

---

## On your phone

**Walk away for coffee. Stay in the loop.** Pair your phone with a single one-use QR scan and follow your desktop sessions from anywhere — while your Mac stays in charge of local files, terminal tools, and signing.

<p align="center">
  <img src="media/demos/phone-qr-sync.webp" alt="Motchi Hub Device Connection paired with the native Motchi Phone Android app scanning a QR code with its live portrait viewfinder, verifying the invite, and sending an encrypted reply" width="840"><br>
  <sub>Motchi Phone Android APK (0.23.22-phone.3): live portrait QR viewfinder, explicit invite review, and encrypted relay chat</sub>
</p>

- **One-use 5-minute QR pairing:** Native Android APK with an offline portrait ZXing live QR scanner (`Scan QR`, `Paste link`, or `Pick QR screenshot`), plus installable iPhone &amp; iPad Safari web app.
- **End-to-end encrypted relay:** AES-256-GCM packets over Cloudflare HTTPS relay or nearby TLS with revocable 30-day device keys — zero VPN or router setup.
- **Your Mac stays in charge:** Check agent context rings, dictate on-device, and send follow-up replies with verified delivery receipts while local tools never leave your desktop.

---

## Supported agents

Connect the AI agents you already sign in to. Every account, quota, and message route is reported honestly — no bundled AI credits required.

| Agent | Paper Plane Messaging | Quota / Credits | Notes |
| --- | :---: | :---: | --- |
| **Codex** | ✓ Verified | ✓ | Exact-chat send/return, receipts &amp; question replies |
| **Claude Desktop (Free)** | ✓ Verified (MCP) | — | Cooperative local MCP round trip; no paid API required |
| **Claude Code** | Conditional | ✓ | Requires eligible Code login &amp; HUD plugin enabled |
| **GitHub Copilot** | ✓ Verified (SDK) | ✓ | Cooperative Paper Plane round trip via Copilot SDK connector |
| **Antigravity** | Conditional | ✓ | Native send/start adapter when local service is running |
| **Hermes Desktop** | ✓ Verified | Provider | Separate task start &amp; completed answer via desktop bridge |
| **OpenCode** | ✓ Verified (MCP) | OpenCode Go | Verified cooperative local MCP round trip (`2.3.0`) |
| **DeepSeek Harness** | Conditional | Balance | Delivery to an open Harness session with client plugin |
| **Cursor** | Monitor + MCP | ✓ | Session &amp; usage monitoring; generic local MCP supported |
| **Qwen Code** | Monitor + MCP | — | Session monitoring; generic local MCP where supported |

<details>
<summary><strong>More monitored agents &amp; model plans (33-entry registry)</strong></summary>

Motchi Hub also monitors sessions and/or quotas for: **Kimi Code**, **TRAE / TRAE CN**, **Qoder / Qoder CN / QoderWork**, **Devin**, **Cline**, **Roo Code**, **Goose**, **Pi / Oh My Pi**, **OpenClaw**, **WorkBuddy**, **CodeBuddy**, **ZCode**, **Factory Droid**, **Kilo Code**, **MiMo Code**, **Grok CLI / Grok Bot**, plus coding-plan quotas for **GLM Coding Plan**, **MiniMax**, and **Volcengine Ark**.

</details>

---

## Download

| Target | Folder | What's inside |
| --- | --- | --- |
| **Desktop** (macOS / Windows / Linux) | [`hub/`](hub/) | Desktop Hub installer links &amp; release notes |
| **Android** (`io.motchi.phone`) | [`phone/`](phone/) | Signed `Motchi-Phone.apk`, SHA-256 checksum &amp; update guide |
| **iPhone &amp; iPad** (Safari PWA) | [`ipad/`](ipad/) | Home Screen web app setup guide &amp; static `pwa/` assets |

### Quick Links

- **Latest Android APK:** [Download Motchi-Phone.apk](https://github.com/101samuelai-ops/motchi-hub/releases/latest/download/Motchi-Phone.apk)
- **Android Checksum:** [Motchi-Phone.apk.sha256](https://github.com/101samuelai-ops/motchi-hub/releases/latest/download/Motchi-Phone.apk.sha256)
- **All Releases:** [github.com/101samuelai-ops/motchi-hub/releases](https://github.com/101samuelai-ops/motchi-hub/releases)
- **Source Repository:** [github.com/101samuelai-ops/Motchi](https://github.com/101samuelai-ops/Motchi)

---

<sub>Motchi Hub incorporates pinned <a href="https://github.com/jazzenchen/agent-hud-open">Agent HUD</a>; retain its licences.</sub>
