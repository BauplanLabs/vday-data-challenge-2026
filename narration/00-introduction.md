# Iteration 0: Introduction - Initializing the Problematic Scenario

## Overview

We first initialize the problematic scenario that our data team finds themselves in.

This iteration sets up a basic data ingestion workflow that will later reveal challenges with data quality and production safety. We'll create a simple pipeline that ingests telemetry data and transforms it, without the safeguards that a production system requires.

## Prerequisites

**Repository Setup**:
- Ensure dependencies are installed: `uv sync --all-extras --all-groups`
- This installs the Bauplan SDK and other required packages

**Bauplan MCP Server (Optional but Recommended)**:
- For enhanced integration, set up the Bauplan MCP server from https://github.com/BauplanLabs/bauplan-mcp-server
- Quick setup:
  ```bash
  git clone https://github.com/BauplanLabs/bauplan-mcp-server.git
  cd bauplan-mcp-server
  uv sync
  uv run python main.py --transport streamable-http
  claude mcp add -t http mcp-bauplan http://localhost:8000/mcp
  ```
- The MCP server can provide standardized access to bauplan for LLMs (controlling which API key is used)
- `uvx bauplan` can also be used to run bauplan commands without the CLI globally installed

## TODO List

### Phase 1: Preparation & Setup
- [ ] Read the README and internalize the skills in the project
- [ ] Check if custom skill `initialize-challenge-scenario` exists

### Phase 2: Custom Skill Creation

A custom skill can help direct the LLM down a certain path. Here, we want the skill to create an initial, naive workflow that later narrative iterations will develop into a WAP workflow.

- [ ] Create custom skill `initialize-challenge-scenario` with S3 data ingestion workflow (if needed)
- [ ] Implement step A: Ingest data from S3 bucket `bauplan-alpha-user-import-uploads` path `user-uploads/case-study-intella/telemetry/raw/` into `telemetry.signal_bronze` in staging branch
- [ ] Implement step B: Create pipeline `ingest-bronze-telemetry` that selects from `telemetry.signal_bronze` and materializes into `telemetry.signal`
- [ ] Implement step C: Merge staging branch into main

### Phase 3: Execution

Run the skill to initialize a naive workflow, preparing for the next iteration (Iteration 01: In plain sight).

- [ ] Run the `initialize-challenge-scenario` skill to initialize code for the data challenge

## Technical Details

### Data Source
- **S3 Bucket**: `bauplan-alpha-user-import-uploads`
- **S3 Path**: `user-uploads/case-study-intella/telemetry/raw/`

### Tables to Create
1. **`telemetry.signal_bronze`** - Raw ingested data from S3
2. **`telemetry.signal`** - Transformed table
