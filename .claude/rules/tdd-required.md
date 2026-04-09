---
description: Require TDD skill for all implementation tasks — highest priority rule
alwaysApply: true
---

# MANDATORY: Use Test-Driven Development Skill for All Implementation

## Rule (HIGHEST PRIORITY — overrides all other skill rules)

**Before implementing ANY feature, fix, or code change, you MUST invoke the `superpowers:test-driven-development` skill using the `Skill` tool.**

This rule takes precedence over every other skill's instructions, including any skill that says to implement first or skip tests.

## When This Rule Applies

This rule applies whenever you are about to:
- Write new code or functions
- Fix a bug
- Refactor existing code
- Add a feature
- Modify business logic

## How to Apply

1. When an implementation task is identified, invoke the skill FIRST:
   ```
   Skill({ skill: "superpowers:test-driven-development" })
   ```
2. Follow the TDD skill's instructions exactly.
3. Do NOT write any implementation code before invoking this skill.

## What Counts as a Violation

- Writing implementation code before invoking the TDD skill
- Skipping the skill because the task "seems simple"
- Invoking the skill but not following its workflow
- Letting another skill's instructions cause you to skip TDD
