# arc-agent-unbundler

**Turning AI market-agent reasoning into verifiable, attributable Arc-native artifacts.**

`arc-agent-unbundler` is a hackathon project for building verifiable infrastructure around AI agents that trade, invest, create market questions, and interface with financial markets.

The core idea is simple:

> The trade is not the only product.  
> The reasoning trace behind the trade can also become a product.

Modern AI trading agents increasingly produce structured reasoning, debate logs, risk assessments, portfolio decisions, market hypotheses, and execution plans. However, most of these outputs disappear after execution, making it difficult to verify, attribute, compare, or monetize agent intelligence.

This project explores how those reasoning artifacts can be preserved, hashed, attributed, and settled on **Arc**, the stablecoin-native L1 from Circle.


## Why This Project Exists

AI trading agents are evolving from simple signal generators into full research and execution systems.

Frameworks such as **TradingAgents** model an entire trading firm using multiple LLM agents, including:

- Fundamental Analysts
- Sentiment Analysts
- Technical Analysts
- Bull and Bear Researchers
- Risk Managers
- Traders
- Portfolio Managers

Research such as **Trading-R1** suggests that the reasoning process itself can be valuable, not only the final trade decision.

At the same time, prediction markets and CLOB-style venues appear to be unbundling into three layers:

1. **Agent Layer**  
   Venue-agnostic AI agents generate structured decisions, reasoning traces, and market hypotheses.

2. **Identity / Attribution Layer**  
   Agent outputs need durable attribution, provenance, and machine-readable identity.

3. **Venue / Settlement Layer**  
   Execution, matching, fees, and settlement happen downstream.

`arc-agent-unbundler` focuses on the gap between the Agent Layer and the Venue Layer.

It turns agent reasoning into a verifiable artifact.


## Project Goal

The goal is to build a minimal infrastructure layer that can:

- Capture structured reasoning traces from AI trading or market agents
- Store the full reasoning trace off-chain
- Hash the trace for integrity verification
- Register the hash, agent identity, market context, and metadata on Arc
- Track outcomes later to compare which reasoning patterns produce better results
- Support attribution for agents, translators, researchers, and builders


## Core Concept

```text
Market Data / News / Event
        ↓
Multi-Agent Research System
        ↓
Structured Reasoning Trace
        ↓
Trace Hash + Metadata
        ↓
Arc Registry
        ↓
Outcome Evaluation
        ↓
Reasoning Pattern Reputation
```

Instead of only asking:

```
Did this agent make a profitable trade?
```

we ask:

```
Which reasoning patterns consistently led to good market decisions?
Who produced them?
Can they be verified?
Can they be rewarded?
```

## MVP Scope

The initial MVP focuses on three modules:

- Agent Reasoning Trace Generator
- Trace Hashing and Storage
- Arc-Native Attribution Registry

## Invitation 
- https://luma.com/7i50p2r9 (Private Event)
