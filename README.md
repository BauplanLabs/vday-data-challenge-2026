# Data Valentine Challenge
## Overview
The "data valentine challenge" is a challenge to help data teams fix something broken in their
stack by focusing on something specific that a busy practitioner can actually do that week (or
within a week).

Although adopting Bauplan might take more than a week, this challenge shows what can be done in a
week (or in a few hours) with Bauplan given a specific scenario.

## Webinar information

#### Webinar Title

    Your data pipeline just broke production… and your heart 💔. Here’s how to protect both.

#### Description:

    "We just onboarded a new space agency and since last night's ingestion, Mercury is flagging
    phantom anomalies across half the fleet. Operators are wasting hours triaging events that
    aren't real. A schema change in the raw telemetry broke our normalization — and bad data went
    straight to production. How do we stop this from ever happening again?"

    That's a real question from a satellite operator to Intella, the company behind mission
    intelligence software, Mercury, that turns raw satellite telemetry into operational awareness
    for fleet operators. When Mercury shows bad data, operators lose the situational clarity they
    depend on to manage spacecraft. An avoidable dashboard glitch becomes a critical mission risk.

    Intella came to Bauplan to make their data pipelines architecturally incapable of corrupting
    production, even as they use AI tools to move faster. Bauplan's git-for-data model runs every
    pipeline on an isolated branch. Data is written, audited for quality, and only then merged to
    production. In this challenge, you'll build the same production-grade telemetry pipeline
    Intella runs. Using Claude Code with custom Bauplan skills, you will: scaffold extract,
    transform, and load steps through a conversation with AI; add automated quality gates; and
    watch the WAP (Write-Audit-Publish) pattern block bad data from reaching production.

    The key insight: Bauplan's branch isolation protects your production data while you let AI
    build your pipelines. Catch bad data before it ships. Always. This is what Intella chose:
    AI-assisted development speed with zero production risk. This pattern works for satellite
    mission intelligence and it will work for your stack too.

## Technical details

Architecture, dependencies, setup, and other technical information can be found in another README
(todo).
