# Filming Prep — "Build an AI Sales Roleplay Coach with a Talking Avatar"

## Before You Hit Record

- [ ] Akapulu dashboard logged in and accessible
- [ ] Avatar already created (don't create on camera)
- [ ] Screen layout: browser (dashboard + call UI) + webcam corner
- [ ] Mic permissions granted in browser
- [ ] Close Slack, notifications off
- [ ] Call Will for final check before recording
- [ ] Have the scenario JSON in `scenario.json` as backup (in case dashboard has issues)

---

## Tutorial Flow

### 0:00 — Hook: Show the Finished Thing (30s)

Show the avatar talking to you in a live sales roleplay. The green stage indicator changes from "discovery" to "objection" to "close" in real-time.

> "I built an AI sales coach that role-plays as a real prospect — throws objections, pushes back, and scores your performance. And watch this — see that stage indicator? Every phase of the conversation has its own instructions, its own behavior, its own tools. That's scenario branching. Let me show you how to build it."

### 0:30 — Bridge from LiveKit Video (30s)

> "In my last video, I built a voice agent with Claude Code and showed you why single-prompt architecture breaks at scale. One system prompt, five tools, and the agent has no concept of conversation phases. I said there's a fix called scenario branching — a state machine where each stage has scoped instructions and scoped tools. Today I'm going to show you what that actually looks like, and we're building it on a platform called Akapulu."

### 1:00 — What is Akapulu (1 min)

> "Akapulu is a managed conversational avatar platform. You define a scenario — that's your conversation flow — you pick an avatar, and you connect them with one API call. The avatar joins a live call, follows your scenario, and responds in real-time."

Show the dashboard briefly — scenarios list, avatars page.

> "The key thing is scenarios. A scenario is a graph of nodes. Each node is a stage of the conversation with its own instructions and its own tools. The LLM calls transition functions to move between stages. That's what we're going to build right now."

### 2:00 — Open the Scenario Builder (1 min)

Go to akapulu.com/scenarios/new/fullscreen/

> "This is the scenario builder. It's a visual editor — if you've used n8n or any workflow tool, this will feel familiar. We've got the Visual view and a JSON view. I'm going to build visually, and at the end I'll show you the JSON it generates."

Click "+ Add node" in the center.

> "Let's start building our sales roleplay coach."

### 3:00 — Build Node 1: Intro (2 min)

Name: `intro`

Task instruction (type this on camera):
> "You are an AI sales prospect. Greet the sales rep warmly. Ask them what company they're from and what they're selling. Be friendly but direct. Once they've introduced themselves and their product, use the transition tool to move to the discovery phase."

Add function: Transition Tool
- Name: `transition_to_discovery`
- Description: "Use this when the rep has introduced themselves and their product"
- Transition to: `discovery`

> "So this first node is the opening of the call. The avatar acts as a prospect, asks the rep what they're selling, and once the intro is done, it transitions to the next stage. The rep doesn't control when stages change — the AI does, based on the conversation."

### 5:00 — Build Node 2: Discovery (2 min)

Click "+ Add node" again.

Name: `discovery`

Task instruction:
> "You are a VP of Sales at a mid-size tech company with 200 employees. You have a $50K annual budget for tools. Act as a realistic prospect during the discovery phase. Answer the rep's questions about your company, team size, current tools, and pain points. Be conversational but don't volunteer too much information — make them ask good questions. If they ask weak or generic questions, give short answers. If they ask specific, thoughtful questions, open up more. Use the transition tool to move to the pitch phase when the rep tries to present their solution."

Add function: Transition Tool
- Name: `transition_to_pitch`
- Description: "Use this when the rep begins presenting their solution or pitch"
- Transition to: `pitch`

> "This is where it gets interesting. The task instruction defines the avatar's persona for THIS stage only. It's a VP of Sales, $50K budget, 200 employees. That context is scoped to the discovery node — the other nodes don't see it. And the avatar rewards good discovery questions by opening up. Bad questions get short answers. That's the coaching built into the scenario."

### 7:00 — Build Node 3: Pitch (1.5 min)

Name: `pitch`

Task instruction:
> "Listen to the rep's pitch carefully. Ask one or two clarifying questions about their product. Show interest but remain cautious — you've been burned by vendors before. If the pitch is vague or feature-focused, ask 'how does this actually help my team?' If the pitch is specific and value-driven, nod along and show genuine interest. Use the transition tool to move to objections after the rep finishes their main pitch."

Add function: Transition Tool
- Name: `transition_to_objection`
- Description: "Use this after the rep has delivered their main pitch"
- Transition to: `objection`

> "Again — the instructions are scoped to this phase. The avatar is listening to the pitch and reacting based on quality. Vague pitch? It pushes back. Specific pitch? It leans in. That feedback is real-time coaching."

### 8:30 — Build Node 4: Objection (2 min)

Name: `objection`

Task instruction:
> "Throw realistic sales objections at the rep. Pick two or three from this list based on what fits the conversation: 'The price seems high for what we'd get.' 'We're already using [competitor] and switching is a pain.' 'I'd need to run this by my CEO before committing.' 'We tried something similar last year and it didn't work.' 'Can you just send me some materials and I'll review them?' Push back if the rep gives a weak response. If they handle the objection well, acknowledge it and move on to the next one. Use the transition tool to move to the close when the rep has addressed your main objections."

Add function: Transition Tool
- Name: `transition_to_close`
- Description: "Use this when the rep has adequately handled the main objections"
- Transition to: `close`

Also add:
- Name: `transition_to_end_bad`
- Description: "Use this if the rep completely fails to handle objections or gets frustrated"
- Transition to: `feedback`

> "This is the hardest part of any sales call, and that's why it's its own node. The avatar picks from realistic objections — price, competitor lock-in, 'I need to talk to my boss.' And notice there are TWO transitions here. If the rep handles objections well, we move to the close. If they bomb, we skip straight to feedback. That branching logic is built into the graph."

### 10:30 — Build Node 5: Close (1.5 min)

Name: `close`

Task instruction:
> "The rep is trying to close. Be receptive but not a pushover. If they ask for a next step like a follow-up call or a trial, agree to it — say something like 'Yeah, I'd be open to a follow-up next week. Send me a calendar link.' If they try to hard-close with pressure tactics, push back gently. After agreeing to a next step or declining, use the transition tool to move to feedback."

Add function: Transition Tool
- Name: `transition_to_feedback`
- Description: "Use this after the close attempt is resolved"
- Transition to: `feedback`

> "Clean close. The avatar agrees to a next step if the rep earned it, or pushes back if they didn't. Then we transition to the most valuable node."

### 12:00 — Build Node 6: Feedback (2 min)

Name: `feedback`

Task instruction:
> "Break character. You are no longer the prospect — you are now a sales coach. Give the rep direct, actionable feedback on their performance. Cover: 1) How was their discovery? Did they ask good questions or generic ones? 2) How was their pitch? Was it specific and value-driven or vague and feature-heavy? 3) How did they handle objections? Did they stay calm and address concerns or get defensive? 4) How was their close? Did they ask for a clear next step? Be encouraging but honest. Mention specific moments from the conversation. Keep it concise since this will be spoken aloud."

Set: `end_after_bot_response: true`

> "This is the payoff. The avatar drops the prospect persona and becomes a coach. It references specific things the rep said during the call — 'when you asked about their team size, that was a great question' or 'when they brought up the competitor, you got defensive instead of acknowledging it.' That's real-time, personalized coaching. And because end_after_bot_response is true, the conversation ends naturally after the feedback."

### 14:00 — Save, Set Role Instruction, Select Avatar (2 min)

Before saving, set the role instruction (global, top of scenario or via settings):
> "Your responses will be converted to audio, so keep them concise and conversational. Avoid special characters, markdown, or bullet points. Do not start sentences with short bursts like 'Sure!' or 'Absolutely!' since short bursts lead to choppy audio. Speak naturally and match the energy of the conversation."

Save the scenario.

> "That's the role instruction — it applies across every node. Think of it as the avatar's personality. The task instructions are what changes per stage."

Show avatar picker, select your existing avatar.

> "I already have my avatar set up. If you need to create one, check the docs — it takes about a minute."

### 16:00 — Start the Call + Live Demo (5 min)

Start the call. Show the UI — avatar video, transcript, stage indicator.

> "Let's see this thing in action. I'm going to roleplay as a sales rep selling a project management tool, and the avatar is going to act as my prospect."

Run through the full conversation:
- Intro: "Hey, I'm James from TaskFlow. We build project management tools for growing teams."
- Discovery: Answer the avatar's questions about your company
- Pitch: Give a deliberate mix of good and mediocre selling
- Objection: Handle 2-3 objections
- Close: Ask for a follow-up meeting
- Feedback: Listen to the avatar coach you

**KEY MOMENT: Point at the stage indicator every time it changes.**

> "See that? We just moved from discovery to pitch. The avatar's instructions completely changed. It's no longer asking me about my company — it's evaluating my pitch. Same avatar, same call, different behavior. That's scenario branching."

### 21:00 — Show the JSON (30s)

Toggle to JSON view in the scenario builder.

> "And if you prefer code — here's the full JSON. Six nodes, transition functions connecting them, scoped instructions per stage. You can version control this, generate it with AI, or build it right here in the visual editor like we just did."

### 21:30 — Why This Matters (1 min)

> "Think about what we just built. Six stages, each with its own instructions, its own behavior, its own transitions. The AI decides when to move between stages based on the conversation — not based on a timer, not based on a button click. The discovery node doesn't know about the objection-handling instructions. The feedback node doesn't have access to the transition tools. Each stage is scoped."

> "Compare that to a single-prompt voice agent with one giant system prompt trying to handle greeting, discovery, pitch, objections, close, and coaching all at once. You saw what that looks like in my last video. It works for a demo. It doesn't work in production."

### 22:30 — CTA + Close (30s)

> "Akapulu is in closed beta right now. If you want to try scenario branching for your own use case — sales training, customer support, healthcare intake, coaching, whatever you're building — head to akapulu.com and contact us for access. Drop a comment telling me what you'd build, and I'll see you in the next one."

---

## Scenario JSON (backup / reference)

```json
{
  "initial_node": "intro",
  "role_instruction": "Your responses will be converted to audio, so keep them concise and conversational. Avoid special characters, markdown, or bullet points. Do not start sentences with short bursts like 'Sure!' or 'Absolutely!' since short bursts lead to choppy audio. Speak naturally and match the energy of the conversation.",
  "nodes": {
    "intro": {
      "task_instruction": "You are an AI sales prospect. Greet the sales rep warmly. Ask them what company they're from and what they're selling. Be friendly but direct. Once they've introduced themselves and their product, use the transition tool to move to the discovery phase.",
      "functions": [
        {
          "name": "transition_to_discovery",
          "type": "transition",
          "description": "Use this when the rep has introduced themselves and their product.",
          "transition_to": "discovery"
        }
      ]
    },
    "discovery": {
      "task_instruction": "You are a VP of Sales at a mid-size tech company with 200 employees. You have a $50K annual budget for tools. Act as a realistic prospect during the discovery phase. Answer the rep's questions about your company, team size, current tools, and pain points. Be conversational but don't volunteer too much information — make them ask good questions. If they ask weak or generic questions, give short answers. If they ask specific, thoughtful questions, open up more. Use the transition tool to move to the pitch phase when the rep tries to present their solution.",
      "functions": [
        {
          "name": "transition_to_pitch",
          "type": "transition",
          "description": "Use this when the rep begins presenting their solution or pitch.",
          "transition_to": "pitch"
        }
      ]
    },
    "pitch": {
      "task_instruction": "Listen to the rep's pitch carefully. Ask one or two clarifying questions about their product. Show interest but remain cautious — you've been burned by vendors before. If the pitch is vague or feature-focused, ask 'how does this actually help my team?' If the pitch is specific and value-driven, nod along and show genuine interest. Use the transition tool to move to objections after the rep finishes their main pitch.",
      "functions": [
        {
          "name": "transition_to_objection",
          "type": "transition",
          "description": "Use this after the rep has delivered their main pitch.",
          "transition_to": "objection"
        }
      ]
    },
    "objection": {
      "task_instruction": "Throw realistic sales objections at the rep. Pick two or three from this list based on what fits the conversation: 'The price seems high for what we'd get.' 'We're already using a competitor and switching is a pain.' 'I'd need to run this by my CEO before committing.' 'We tried something similar last year and it didn't work.' 'Can you just send me some materials and I'll review them?' Push back if the rep gives a weak response. If they handle the objection well, acknowledge it and move on to the next one. Use the transition tool to move to the close when the rep has addressed your main objections.",
      "functions": [
        {
          "name": "transition_to_close",
          "type": "transition",
          "description": "Use this when the rep has adequately handled the main objections.",
          "transition_to": "close"
        },
        {
          "name": "transition_to_end_bad",
          "type": "transition",
          "description": "Use this if the rep completely fails to handle objections or gets frustrated.",
          "transition_to": "feedback"
        }
      ]
    },
    "close": {
      "task_instruction": "The rep is trying to close. Be receptive but not a pushover. If they ask for a next step like a follow-up call or a trial, agree to it — say something like 'Yeah, I'd be open to a follow-up next week. Send me a calendar link.' If they try to hard-close with pressure tactics, push back gently. After agreeing to a next step or declining, use the transition tool to move to feedback.",
      "functions": [
        {
          "name": "transition_to_feedback",
          "type": "transition",
          "description": "Use this after the close attempt is resolved.",
          "transition_to": "feedback"
        }
      ]
    },
    "feedback": {
      "task_instruction": "Break character. You are no longer the prospect — you are now a sales coach. Give the rep direct, actionable feedback on their performance. Cover: How was their discovery — did they ask good questions or generic ones? How was their pitch — specific and value-driven or vague and feature-heavy? How did they handle objections — stay calm and address concerns or get defensive? How was their close — did they ask for a clear next step? Be encouraging but honest. Mention specific moments from the conversation. Keep it concise since this will be spoken aloud.",
      "end_after_bot_response": true
    }
  }
}
```

## YouTube Details

**Title:** Build an AI Sales Roleplay Coach with a Talking Avatar (Scenario Branching)

**Description:**
```
In my last video, I showed you why single-prompt voice agents break at scale. Today I'm showing you the fix — scenario branching.

I built an AI sales roleplay coach using Akapulu, a managed conversational avatar platform. The avatar acts as a realistic prospect, throws objections, and coaches you on your performance — all in real-time, with each stage of the conversation running independently.

Timestamps:
0:00 — Demo: AI Sales Coach in Action
0:30 — Why Single-Prompt Agents Break (Recap)
1:00 — What is Akapulu
2:00 — Building the Scenario (Visual Editor)
14:00 — Connecting the Avatar
16:00 — Live Sales Roleplay Demo
21:00 — The JSON Behind It
21:30 — Why Scenario Branching Matters
22:30 — Closed Beta Access

Akapulu (closed beta): https://akapulu.com
Akapulu Docs: https://docs.akapulu.com
Previous video (LiveKit Agent Skills): https://youtu.be/92_H7pTf22k

#Akapulu #VoiceAI #AIAvatar #ScenarioBranching #SalesTraining #AIAgents
```

**Tags:** akapulu, voice ai, ai avatar, scenario branching, ai sales training, sales roleplay, ai coach, conversational ai, ai agent tutorial, talking avatar

**Thumbnail:** You talking to the avatar on screen, stage indicator visible showing "OBJECTION", text overlay "AI SALES COACH"

## If Something Breaks

- Dashboard won't save scenario: paste the JSON from this file into the JSON view and save
- Avatar won't connect: refresh the page, try again. If still broken, demo with the healthcare scenario as backup
- Stage indicator not showing: still works, just narrate "we're now in the objection phase" manually
- Call quality is bad: use a wired internet connection, close other tabs
