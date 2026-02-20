# AGENT.md — Lumminary CLI for AI Agents

This document explains how to use the Lumminary CLI as an AI agent.

## Overview

The `lumminary` CLI provides genetic data and DNA analysis via the Lumminary API.

## Prerequisites

```bash
lumminary config set --api-key <key>
```

## All Commands

### Config

```bash
lumminary config set --api-key <key>
lumminary config set --base-url <url>
lumminary config show
```

### Items

```bash
lumminary list                      # List all items
lumminary list --json               # JSON output
lumminary get <id>                  # Get item details
lumminary get <id> --json           # JSON output
```

## Tips for Agents

1. Always use `--json` when parsing results programmatically
2. Use `lumminary list --json` to get all items as structured data
3. Use `lumminary get <id> --json` for detailed item information
4. All commands return structured data suitable for automation
