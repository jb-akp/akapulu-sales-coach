# Filming Prep — "Build an AI Sales Roleplay Coach with a Talking Avatar"

## Before You Hit Record

- [ ] Akapulu dashboard logged in and accessible
- [ ] Avatar already created (don't create on camera)
- [ ] Scenario tested — all 6 nodes firing, feedback works
- [ ] Screen layout: browser (dashboard + call UI) + webcam corner
- [ ] Mic permissions granted in browser
- [ ] Close Slack, notifications off
- [ ] Call Will for final check before recording
- [ ] Have `firstscenario.json` as backup
- [ ] Pre-record one full test call for b-roll clips (hook + demo backup)

---

## Tutorial Flow

### 0:00 — Hook (30s)

**VISUAL: Screen recording of the call UI — avatar talking, stage indicator showing "feedback", transcript visible with the coaching text. Your webcam is NOT on screen yet. Just the product.**

> "This AI avatar just roasted my sales pitch. It told me my discovery was lazy, my pitch was too feature-heavy, and I got defensive on the pricing objection. And honestly? It was right."

**VISUAL: Cut to talking head — you, looking at camera, webcam fills most of the frame. No screen share.**

> "In this video I'm going to show you how I built this — an AI sales coach that roleplays as a prospect, throws real objections, and coaches you on what you did wrong. And each stage of this conversation runs completely different instructions. I'll show you how to build it from scratch."

### 0:30 — What We're Building + Bridge (30s)

**VISUAL: Still talking head. Quick, direct to camera.**

> "Quick context. In my last video I built a voice agent with one system prompt and five tools, and I showed you why that breaks at scale. I mentioned a concept called scenario branching — where each stage of a conversation gets its own instructions and its own tools. Today we're building that. The platform is called Akapulu. My team and I built it. Let's jump in."

### 1:00 — Dashboard (30s)

**VISUAL: Screen share — Akapulu dashboard, full screen. Webcam small in corner. Mouse moves to scenarios, then avatars as you mention them.**

> "This is Akapulu. Scenarios on this side, avatars on this side. I've already got an avatar, so we're going straight to the scenario builder."

**VISUAL: Click into scenario builder. Blank canvas with dotted grid and "+ Add node" button fills the screen.**

> "Visual editor. If you've used n8n, this will feel familiar. Let's build."

### 1:30 — Build the Scenario (10 min)

**VISUAL: Screen share stays up the entire build. Webcam small in corner. Viewer watches you type instructions and drag connections in real-time. Never cut away to talking head during the build — the screen IS the content.**

**Node 1: Intro (45s)**

**VISUAL: Click "+ Add node". Node editor opens. Type the node name "intro". Type task instruction. Click add function > Transition Tool.**

> "First node, intro. Avatar greets the rep, asks what they're selling. I add a transition — once the rep introduces themselves, we move to discovery. Done. Next node."

**Node 2: Discovery (1.5 min)**

**VISUAL: Add second node. Type "discovery". Type task instruction — viewer sees the VP of Sales persona being written in real-time. Then click add function, add transition, drag arrow from intro to discovery on the canvas.**

> "Discovery. This is where it gets interesting. I'm writing the avatar as a VP of Sales — 200-person company, $50K budget for tools. It answers questions but doesn't give anything away for free. Lazy questions get one-word answers. Good questions get real information. The rep is being coached and they don't even know it."

**VISUAL: Drag the arrow on the canvas connecting intro → discovery. Show the visual connection forming.**

> "When the rep starts pitching, we transition. Watch — I drag this arrow to the pitch node. The entire instruction set swaps. Same avatar, same call, different brain."

**Node 3: Pitch (1 min)**

**VISUAL: Add node, type "pitch", type instruction. Drag arrow from discovery → pitch.**

> "Pitch. Avatar evaluates what the rep says. Vague pitch? 'How does this actually help my team?' Specific pitch? Genuine interest. You'll know immediately if your pitch landed based on how the avatar reacts."

**Node 4: Objection (1.5 min)**

**VISUAL: Add node, type "objection". Add TWO transition functions. Drag TWO arrows — one to "close", one to "feedback". The visual branching on the canvas is the money shot. Zoom out slightly so viewer sees the full graph forming.**

> "Objections. Price is too high. Already using a competitor. Need to talk to my CEO. One at a time. And here's the key —"

**VISUAL: Point/hover cursor over the two arrows on the canvas.**

> "Two paths out of this node. Handle objections well, move to close. Bomb them — get defensive, get frustrated — skip straight to feedback. The graph adapts to the conversation. That's the branching."

**Node 5: Close (45s)**

**VISUAL: Add node, type "close", add transition to feedback. Drag arrow.**

> "Close. Avatar is open to a follow-up if the rep earned it. Pressure tactics get pushback. After they agree on next steps, we transition to the last node."

**Node 6: Feedback (1.5 min)**

**VISUAL: Add node, type "feedback". Type the coaching instruction — viewer sees "Break character. You are no longer the prospect — you are now a sales coach..." being typed. Toggle end_after_bot_response. No transition function added (it's a terminal node).**

> "Feedback. This is the whole point. Avatar breaks character completely. No longer a prospect — now it's a coach. It gives you specific feedback. 'Your discovery was solid but you didn't dig into pain points.' 'You got defensive when I brought up the competitor.' It pulls from the actual conversation you just had."

**VISUAL: Toggle the end_after_bot_response switch.**

> "And this flag — end after bot response — means the call ends naturally after coaching. Clean."

**Role instruction + Save (30s)**

**VISUAL: Open role instruction field (wherever it lives in the UI — settings or top of scenario). Type the global instruction. Then click Save. Then show the avatar picker, select your avatar.**

> "Last thing — role instruction. Global personality across all nodes. Keep it short, speak naturally, no markdown. Save. Avatar's set. Let's run it."

**VISUAL: Zoom out on the canvas one last time — show the FULL graph with all 6 nodes connected. Hold for 2-3 seconds. This is the screenshot-worthy moment. The viewer sees the complete scenario they just built.**

### 12:00 — Live Demo (5-6 min)

**VISUAL: Switch to the call UI (localhost:3000/default). Full screen — avatar video on left, transcript on right, stage indicator visible at top. Webcam small in corner. This is the "watch it work" section.**

> "I'm selling a project management tool called TaskFlow. Let's see what happens."

**VISUAL: Click start call. Avatar appears. Stage indicator shows "intro".**

Run the conversation naturally. Don't over-narrate. Comment only at transitions:

**Intro → Discovery:**
**VISUAL: Stage indicator changes from "intro" to "discovery". Point cursor at it briefly.**
> "Stage just changed. Discovery. Different instructions now."

**Discovery → Pitch:**
**VISUAL: Stage indicator changes to "pitch".**
> "Pitch. Watch the reaction."

**Objection:**
**VISUAL: Stage indicator shows "objection".**
> "There it is. Price objection."

**Feedback:**
**VISUAL: Stage indicator changes to "feedback". Avatar starts coaching. DO NOT TALK. Let the avatar's coaching play in full — the viewer hears the AI giving specific, personalized feedback. This is the climax of the video. 30-45 seconds of just the avatar talking.**

After it finishes:

**VISUAL: Cut to talking head — you, direct to camera. No screen share.**

> "Six stages. Six sets of instructions. The AI decided when to move between them based on the conversation. No scripts, no buttons, no timers."

### 18:00 — JSON View (20s)

**VISUAL: Switch back to screen share — Akapulu scenario builder. Click the "JSON" toggle in the top right. Full JSON fills the screen. Scroll slowly so viewer sees the node structure.**

> "For the developers — here's the raw JSON. Six nodes, transition functions, scoped instructions. Version control this, generate it with AI, or build it visually like we just did."

### 18:20 — Why This Matters (45s)

**VISUAL: Talking head. Direct to camera. No screen share. This is your authority moment — just you and the viewer.**

> "Most people build AI agents with one massive prompt and hope it figures out the right behavior at the right time. For a demo, that works. For production — real users, real conversations — it falls apart. What we just built is structure. Each stage scoped. Each transition intentional. And you don't have to be a developer to build it — you just watched me do it in a drag-and-drop editor in 10 minutes."

### 19:00 — CTA (20s)

**VISUAL: Talking head with akapulu.com shown as text overlay or lower third.**

> "Akapulu is in closed beta. If you want to build something like this — sales training, support, healthcare, coaching — head to akapulu.com and reach out. We're working directly with early users. Drop a comment with what you'd build. See you in the next one."

---

## Recording Order (what to film when)

You don't film in video order. Film in this order for efficiency:

1. **Screen recording: the full build** (1:00 - 11:30) — scenario builder, all 6 nodes, connections, save. One continuous take. ~15 min of raw footage, cut to 10.

2. **Screen recording: the live demo** (12:00 - 17:30) — start call, full roleplay, feedback. One take. If it breaks, restart the call. ~10 min raw, cut to 5-6.

3. **Screen recording: JSON toggle** (18:00) — quick 20-second clip.

4. **Talking head: hook + bridge + why it matters + CTA** (0:00 - 1:00 and 18:00 - 19:20) — film all talking-head sections back to back in one sitting. ~5 min of raw footage.

5. **B-roll from test call** — grab clips of the stage indicator changing, the feedback text scrolling, the avatar talking. Use these for the hook intro before the talking head appears.

---

## Scenario JSON (backup)

Use `firstscenario.json` in content-engine directory — that's the latest tested version.

---

## YouTube Details

**Title:** Build an AI Sales Roleplay Coach with a Talking Avatar (Scenario Branching)

**Description:**
```
In my last video, I showed you why single-prompt voice agents break at scale. Today I'm showing you the fix — scenario branching.

I built an AI sales roleplay coach using Akapulu — a managed conversational avatar platform my team and I built. The avatar acts as a realistic prospect, throws objections, and coaches you after the call. Each stage of the conversation runs independently with its own instructions and transitions.

Timestamps:
0:00 — Demo: AI Sales Coach in Action
0:30 — What We're Building
1:00 — Akapulu Dashboard
1:30 — Building the Scenario
12:00 — Live Sales Roleplay Demo
18:00 — The JSON Behind It
18:20 — Why This Matters
19:00 — Closed Beta Access

Akapulu (closed beta): https://akapulu.com
Akapulu Docs: https://docs.akapulu.com
Previous video (LiveKit Agent Skills): https://youtu.be/92_H7pTf22k

#Akapulu #VoiceAI #AIAvatar #ScenarioBranching #SalesTraining #AIAgents
```

**Tags:** akapulu, voice ai, ai avatar, scenario branching, ai sales training, sales roleplay, ai coach, conversational ai, ai agent tutorial, talking avatar

**Thumbnail:** You talking to the avatar on screen, stage indicator visible showing "OBJECTION", text overlay "AI SALES COACH"

## If Something Breaks

- Dashboard won't save: paste JSON from `firstscenario.json` into JSON view
- Avatar won't connect: refresh, try again. Backup: demo with healthcare scenario
- Stage indicator missing: narrate "we're now in objection phase" manually
- Call quality bad: wired connection, close other tabs
- Pitch or close node skips: keep talking, conversation still flows
