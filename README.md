# Agent Prompt Injection Shield

## Problem
AI agents execute malicious instructions embedded in untrusted content.

## Solution
A lightweight policy+taint middleware that labels untrusted inputs and blocks dangerous tool invocations.

## Quick start
```bash
python3 -m pip install -r requirements.txt || true
python3 src/main.py
```

## Why this exists
Built as part of a daily public effort to solve real agent reliability problems.
