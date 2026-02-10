# Data Valentine Challenge
## Webinar information

#### Title

    Let AI Build Your Pipelines Without Breaking Your Heart 💔 (...or Production)

#### Description:

    In this challenge, you'll use Claude Code with custom Bauplan skills to build a complete data
    pipeline in minutes — with git-like branch isolation that makes it impossible for humans or AI
    to corrupt production. Fast development made safe by architecture.

    You’ll walk away with knowing how AI can:
    * scaffold an entire data pipeline
    * add automated quality gates
    * use the WAP (Write-Audit-Publish) pattern to keep production safe

## Challenge Overview
The "data valentine challenge" is a demo of how a product or tool can address a scenario that data
teams may come across when there is something broken in their tech stack. The demo focuses on
something specific that a busy practitioner can actually do that week (or within a week).

Although it may take more than a week to convince your company to adopt Bauplan, this challenge
shows what can be done in a week (or in a few hours) with Bauplan given a specific scenario.

### Scenario
Imagine you're developing software that looks for data anomalies. Having "bad" data can
significantly impact sensitivity to recognize anomalies and if that bad data is inconsistent it can
make it difficult to know when your software is inaccurate or imprecise. In other words, if you're
inconsistently allowing invalid data into your system then you're making a hard problem impossible.

This scenario is based on a use case for Intella, a tech company developing a satellite operations
software called "Mercury", and how they ensure that their services are as reliable as possible.
Mercury uses machine learning to detect when satellite telemetry (health and status information)
shows anomalies which may mean defective or deteriorating hardware. Satellite operators use Mercury
to monitor their fleet of satellites to know when satellite communications and data are reliable
and available.

In this demo, we explore how a bad data pipeline can be prevented (or fixed) using Bauplan's
git-for-data framework. We build a production-grade data ingestion pipeline for telemetry of a
simple class of satellites using Claude Code, Bauplan skills, and custom skills that uses a
write-audit-publish (WAP) workflow. We then discuss subsequent benefits such as how Bauplan can
improve confident usage of AI tools to develop faster with safe access to lakehouse data without
polluting the lakehouse itself.

The key insight: Bauplan's branch isolation protects your production data while you let AI
build your pipelines. This pattern works for satellite mission intelligence and it will work for
your stack too.

### Layout

At the top level of this repository, you'll find what we used to bootstrap the scenario. Then there
are three useful directories we will work from:

- `narration` - Narrative iterations that guide the demo
- `lakehouse_workflow` - Python scripts for lakehouse operations
- `challenged_pipeline` - Bauplan data pipeline developed during the challenge

## Getting Started

To begin the Valentine Data Challenge, prompt your LLM with:

> I would like to start the Valentine Data Challenge story.

The LLM will guide you through the narrative iterations in the `narration/` directory, starting with `00-introduction.md`.
