<div align="center">

<img src="assets/banner.webp" alt="adhd-exam-crammer banner" width="100%" />

<h1 style="font-size: 2.5em; margin: 0.5em 0 0.25em;">⚡ ADHD Exam Crammer</h1>

<p><strong>Stop starring study repos at 2 AM and never opening them. Your exam is in 48 hours—install this in 30 seconds and actually pass.</strong></p>

<p align="center" style="display: flex; justify-content: center; align-items: center; gap: 8px; flex-wrap: wrap;">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License: MIT" height="20" style="display: inline-block; height: 20px; width: auto; vertical-align: middle;" /></a> <a href="https://agentskills.io"><img src="https://img.shields.io/badge/Standard-Agent%20Skills%20(SKILL.md)-blue" alt="Agent Skills" height="20" style="display: inline-block; height: 20px; width: auto; vertical-align: middle;" /></a> <a href="#30-second-install-pick-your-platform"><img src="https://img.shields.io/badge/Works%20With-Claude%20%7C%20Antigravity%20%7C%20Gemini%20%7C%20ChatGPT-black" alt="Works With" height="20" style="display: inline-block; height: 20px; width: auto; vertical-align: middle;" /></a>
</p>

</div>

---

### The Problem (You Already Know This Loop)
You have 4 past papers, 200 slides of notes, and zero executive function left. You open an AI chat and type *"help me study."*

It replies with a 2,000-word essay, a fake 14-day schedule, and "interleaved study blocks." Your brain immediately flatlines, you close the tab, and you go scroll reels instead.

### The Fix
**`adhd-exam-crammer`** is a drop-in **Agent Skill (`SKILL.md`)** built specifically for neurodivergent (ADHD) brains in crunch mode. It kills decision fatigue, reverse-engineers your past papers to find the exact 20% of topics worth 60–80% of the marks, and feeds you **one exam-ready answer at a time**—so all you have to do is type `next`.

---

## Normal AI vs. `adhd-exam-crammer`

| | Default AI Chat | `adhd-exam-crammer` |
| :--- | :--- | :--- |
| **Starting Friction** | Asks you what you want to learn | Maps your PYQs & tells you the exact order for max marks/min |
| **Output Size** | Overwhelming walls of text | **1 micro-block per turn** (instant completion dopamine) |
| **Study Strategy** | Unrealistic interleaving | **Zero interleaving in a crunch** — locks one high-yield cluster at a time |
| **Exam Readiness** | Generic textbook summaries | Pastel visual intuition, exact PYQ phrasings, notes-diagram cues, tables & **Common Traps** |
| **Retention** | Passive reading illusion | **2-question micro active recall** before you move on |

---

## What Every Turn Gives You

Every single topic follows one strict, zero-fluff 6-part format:

1. **Progress Header:** `[Block X • Topic Y/Z • Frequency]` so you always feel forward momentum.
2. **The Core Intuition (10 seconds):** One plain-English analogy so your brain gets *how* it works before touching jargon.
3. **Visual Intuition (Minimalist Pastel — No ASCII):** A clean, low-noise pastel diagram (SVG/HTML or pastel Mermaid) purely for understanding—always paired with an explicit note that it does **not** replace the standard diagram from your notes/textbook.
4. **PYQ Versions Asked:** Exact past-paper phrasings and mark weightages so you recognize the question in the exam hall.
5. **Actual Answer to Write in Exam:** Copy-ready structure—crisp opening definition, which diagram from your notes to draw (plus must-label parts), comparison table or numbered points, and key formulas/rules.
6. **Common Exam Trap + Micro Active Recall (2 Questions Max):** The #1 mark-losing mistake plus a fast 2-question retrieval check. Answer them, or type `next` / `skip` to keep momentum alive.

```mermaid
flowchart LR
    classDef blue fill:#E0F2FE,stroke:#7DD3FC,color:#1E293B
    classDef pink fill:#FCE7F3,stroke:#F9A8D4,color:#1E293B
    classDef mint fill:#DCFCE7,stroke:#86EFAC,color:#1E293B
    classDef amber fill:#FEF3C7,stroke:#FCD34D,color:#1E293B

    A["RS-232: 1 Wire + GND"]:::blue --> B["Noise Shifts Signal"]:::pink --> C["Corrupted Data"]:::pink
    D["RS-485: Twisted A & B"]:::mint --> E["Equal Noise on Both"]:::amber --> F["Difference Cancels Noise"]:::mint
```
*Sample visual intuition aid — never replaces the formal diagram from your notes for the exam.*

---

## 30-Second Install (Pick Your Platform)

Built on the open **Agent Skills standard (`SKILL.md`)**—one folder works across agentic IDEs, CLIs, and web chats.

### 1. Google Antigravity / Claude Code / Gemini CLI / Cursor
Clone once, then copy the inner `adhd-exam-crammer/` folder into your agent's skills directory:

```bash
git clone https://github.com/Powar-Goutxm/adhd-exam-crammer.git
```

* **Antigravity (Global — every workspace):**
  ```bash
  cp -r adhd-exam-crammer/adhd-exam-crammer ~/.gemini/antigravity/skills/
  ```
* **Antigravity (Current workspace only):**
  ```bash
  mkdir -p .agents/skills && cp -r adhd-exam-crammer/adhd-exam-crammer .agents/skills/
  ```
* **Claude Code (Global):**
  ```bash
  cp -r adhd-exam-crammer/adhd-exam-crammer ~/.claude/skills/
  ```
* **Gemini CLI (Global):**
  ```bash
  cp -r adhd-exam-crammer/adhd-exam-crammer ~/.gemini/skills/
  ```
* **Cursor:**
  ```bash
  mkdir -p .cursor/skills && cp -r adhd-exam-crammer/adhd-exam-crammer .cursor/skills/
  ```

### 2. Claude Web & Desktop
1. Download this repo as a ZIP (or compress the inner `adhd-exam-crammer/` folder so `adhd-exam-crammer/SKILL.md` is at the ZIP root).
2. Open **Claude** → **Customize** → **Skills** → **Add** → upload `adhd-exam-crammer.zip`.
3. Toggle it **ON**.

### 3. Gemini Gems / ChatGPT / Local LLMs (Ollama, LM Studio, Open WebUI)
1. Open [`adhd-exam-crammer/SKILL.md`](adhd-exam-crammer/SKILL.md) and copy everything **below** the `---` YAML header.
2. Paste it into **Gemini Gem Instructions**, **ChatGPT Custom GPT / Project Instructions**, or your local model's **System Prompt**.

---

## Don't Just Star It — Run Your First Session Right Now

1. Drop your **syllabus**, **3–4 past question papers (PDF/images)**, and whatever **notes** you have into the chat or workspace.
2. Paste this exact first message:

```text
Use the adhd-exam-crammer skill. My exam is on [DATE]. Map all PYQs to my syllabus, find the paper pattern, and build a realistic block schedule for maximum marks in minimum time.
```

3. Pick **Block 1**, read the micro-block, and type **`next`** until you're done.

### Mid-Session Commands
* `next` — Mark current topic done and load the next highest-yield topic.
* `skip` — Defer the current topic to the end of the block and load the next one.
* `quiz me` — Rapid 3-question recall drill on topics you just finished.
* `blurting` — Brain-dump everything you remember on a topic; get graded *only* on what you missed.

---

## Repo Structure

```text
adhd-exam-crammer/
├── README.md
├── LICENSE
├── assets/
│   └── banner.webp
└── adhd-exam-crammer/          # <-- Copy or zip THIS folder for Agent Skills / Claude
    └── SKILL.md
```

## Contributing
Built something that helps ADHD brains survive brutal exams faster—like a 1-page night-before formula sheet or diagram drill mode? Open a PR. Keep it zero-fluff.

## License
MIT