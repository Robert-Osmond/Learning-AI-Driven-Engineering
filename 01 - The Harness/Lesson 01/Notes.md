# Lesson 01 – AI-Driven Engineering: Foundations (Session 1)

Section: The Harness | Status: Text read by Claude, your read pending | Video: [ ] | Text lesson: [ ] | Try it now: [ ] 1  [ ] 2  [ ] 3  [ ] 4  | Quick check: [ ]
Source file: C:\Robert Osmond\Learning AI Driven Engineering\The Harness - Foundations.docx

## Key ideas
- **The shift:** companies are being rebuilt with AI as their "operating system" (Diana Hu, YC). Two ingredients: the business written down where the AI can read it (context), and a closed loop (act, check, adjust; every mistake becomes a rule).
- **HAL** (StationX's AI OS) is mostly folders of plain text: procedures, small tools, memory. 2,000+ procedures, 1,300+ tools.
- **Security angle:** a shared AI memory must be locked down (least privilege per team). Somebody has to design that.
- **Vibe coding is not enough.** It is "the first five minutes". Real products need architecture, security, testing, deployment and more. Code was never the hard part.
- **AI-driven engineering = you keep the deciding, the AI does the doing**, across every discipline, not just code. Karpathy calls the same thing "agentic engineering".
- **Proof:** Nathan's builds (StationX Labs, PHP2Shell patching 20 servers in about 2 hours, a WordPress login bypass found by multi-model review) plus 822+ job ads (Oct 2026) asking people to build with AI, naming Claude Code and MCP.
- **Four tiers** (how much system is built around the model):
  1. Harness: Claude Code, Codex, Cursor, Gemini CLI. Model + tools = agent.
  2. Personal AI: plus memory, identity, skills (context engineering).
  3. AI infrastructure: plus orchestration (fleets of agents) and governance (guardrails). It compounds.
  4. Shared infrastructure: the same system shared by a team (HAL).
- **"System over intelligence":** a simple model in a strong system beats a brilliant model with no system. You are the architect and the AI is the labourer.
- **Six steps:** Screen (what could go wrong, how much rigour?), Frame (worth building at all?), Spike (test the riskiest unknown cheaply), Build (from a spec, not a vibe), Verify (other agents attack the work), Gate (nothing ships until proven safe). The rule underneath: *you are in charge*.
- **The steps are enforced by tools** (hooks, scripts, commands, skills), not by asking the AI nicely, because the AI is **spiky** (brilliant in some areas, useless in others) and **stochastic** (gives different answers on different runs).
- "You can outsource your thinking, but you can't outsource your understanding."
- **Program map:** Phase 1 the Harness (Sessions 2-8: drive Claude Code well), Phase 2 Build It (Sessions 9-15: your own assistant and infrastructure), Phase 3 One Tool End to End (Session 16 onwards: the six steps on a "is this domain/IP/URL/file malicious?" tool).

## Try it now – 4 exercises (thinking exercises, about 10 minutes in total)

### 1. Split your own week into doing and deciding (3 min), after "What AI-driven engineering is"
Write down five things you did at work last week. Mark each one **doing** or **deciding**. Then answer: which of the two took up most of your week? Which one piece of doing would you hand over first?
*Why it matters: that piece of doing is a good first candidate for your project later in the program.*

| # | What I did last week | Doing / Deciding |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

Most of my week was:
The piece of doing I'd hand over first:

### 2. Watch the job closest to yours (2-5 min), in "Every security job, done by agents"
Pick the HAL recording nearest to what you do (Security leadership, SOC, Pen testing, GRC, Cloud, AppSec, ... OT security) and watch it with two questions in mind. Say your answers out loud before reading on, and watch it again if you can't answer the second one.
Recording I watched:
1. What was the doing? (What did the AI actually carry out?)
2. Where did the person stay in charge? (What did it not do without being told it could?)

### 3. Which tier are you on today? (2 min), after "The four tiers"
Be honest: if you've only ever typed into a chat window, you're not on tier one yet, and that's a fine place to start.
1. My tier today is...
2. The one thing I'd need to add to reach the next tier is...

### 4. Name the six steps without looking (1 min), after "The six steps"
Don't scroll up. Say the six steps out loud, in order, with a few words on what each one is for, then check yourself.
My attempt:

## Your first week (from the lesson)
- [ ] Pick your project: what you're doing all this for (a function in your job, a consultancy, a business)
- [ ] Work through the workbooks in order from the AI-Driven Engineering workshops hub; join Tiron and Damian's follow-along sessions
- [ ] Read the latest monthly Claude Code update
- Later, not yet: install Claude Code (Session 2), request the HAL Vault + Skeleton (Phase 2, needs a GitHub username)

## Quick check: 5 questions at the end (answer from memory first; fewer than 4 right means reread those sections and try again tomorrow)
1. What turns a language model into an agent?
2. Someone's AI remembers their standards and reuses skills, but can't run a fleet of agents and has no guardrails. Which tier are they on?
3. You're building a tool that handles customers' personal data. Which of the six steps comes first, and what does it ask?
4. What does "system over intelligence" mean?
5. The AI says the job is finished and it works. Can it ship?

My answers:
1.
2.
3.
4.
5.

## Questions / things to revisit
-
