# Hi, I'm Das

AI Engineer. I build AI agents that do the work end to end, and the evals that show when to trust them.

## At work

At [Newo.ai](https://newo.ai) I own and maintain an AI service that automates the work of my whole department. The MVP is working, and I am extending it to the full loop.

- **From report to tested fix.** A report lands in Slack. The service picks it up, triages it, opens the tickets and hands them to an investigator agent, which gathers the evidence, fixes the problem, tests the fix in chat and by voice, and comes back with the result.
- **From spec to finished agent.** A spec goes in, a finished voice or chat agent comes out.
- **One human gate.** The service asks an engineer once, before anything reaches a production account.

The code belongs to my employer, so there is no repo to show. I learned that work by doing it by hand first: more than 50 voice and chat agents from scratch in my first year.

## In the open

- **[auditable-front-desk](https://github.com/dassmod/auditable-front-desk)**: a receptionist agent whose every booking leaves a trace a stranger can re-check. The model proposes a booking, three guards in plain code decide, and a replay re-runs each deterministic step of the trace. Replay does not check the model's own choices, or whether the inputs were true. An eval set of nine cases scores the bookings and the refusals: in the first model run, 8 of 9 cases pass in every run. The tests are checked too: a script breaks the code in 38 places, and a test fails for each one. It runs as a FastAPI service in Docker.

- **[smart-repetition-agent](https://github.com/dassmod/smart-repetition-agent)**: a LangGraph tutor over my own notes. Claude asks free-text questions and grades the answers, FSRS schedules the reviews, and a signed proof of learning settles on Ethereum Sepolia (testnet). It also has a search by meaning over the notes, with local embeddings; the tutor dialogue does not call it yet. Parked since August 2026.

- **[proof-of-agent-run](https://github.com/dassmod/proof-of-agent-run)**: a replay engine for AI agent runs. It re-derives the steps a machine can re-derive and reports what matched, what diverged, and what it could not check. The front desk uses it. Python, standard library only, so `python3 check.py` runs with no install.

## AI safety research

Weekend research sprints with [Apart Research](https://apartresearch.com), each one written up as a report.

- Swarm Alignment Hackathon, November 2026, team of two: **top 10% of 437 submissions**
- AI x Epistemics Research Sprint, November 2026, solo: **top 25% of 466 submissions**

## Plain Strata

A podcast and newsletter on AI verifiability and safety: how we check what an AI did, and how we know it is safe to rely on. Full depth, plain language, no hype. 45 episodes by December 2026. [Website](https://plainstrata.com/) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/plain-strata/id6783455764)

## Coursework

[nft-gated-dao](https://github.com/dassmod/nft-gated-dao) is a Solidity course project ported from Hardhat to Foundry. It has 36 tests, and they catch five hand-made mutations.

## What I reach for

**In the open repos:** Python · Claude API · LangGraph · tool calling with guards in plain code · retrieval by meaning with local embeddings (the retrieval step of RAG) · FastAPI · Docker · GitHub Actions · Solidity and Foundry

**Evals and checks:** test sets and graders · tracing and replay · tests checked by planted code breaks · repeated identical runs · preregistered experiments

**In private code, at work and in my own agent systems:** Claude Agent SDK · multi-agent orchestration · MCP servers · SQL · Twilio and WebRTC

## What I'm about

I believe technology should spread capability, not concentrate it. Blockchain can change how trust works between people, and AI can make ordinary people more capable. I want to build where the two meet: AI that no single company holds the off switch for, and agents whose runs anyone can check.

## Connect

[dasmod.xyz](https://dasmod.xyz) · [Plain Strata](https://plainstrata.com/) · [LinkedIn](https://www.linkedin.com/in/dastan-modubash) · [X](https://x.com/dassmod) · dasmodubash@gmail.com
