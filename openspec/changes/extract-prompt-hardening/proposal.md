# Proposal: Extract Prompt Hardening

## Why

In production (`gpt-5.6-luna`) the following real dialogue occurred:

1. User sent `I'll tackle the bugs` → bot replied with the non-learning ack ("Got it 👍 Send me a word…").
2. User followed up with `I'll tackle the bugs - ты добавил в изучение?` → bot offered candidates `тк`, `ты`, `ты добавил в изучение?` (Russian fragments).

Two failures in the extraction step (`extract_candidates`):

- A clear target-language phrase the user wants to remember was classified as non-learning text.
- When Russian meta-text was present, the model returned native-language tokens as `front` values, violating the "front must stay in the target language" rule.

This is a prompt + contract issue, not a model-capability issue. The current `_EXTRACT_SYSTEM` prompt is too loose on both axes.

## Scope

**In scope:**
- Tighten the extraction system prompt so that:
  - plain target-language words / short phrases / full sentences the user is sending *to learn* are treated as learning requests;
  - candidates are **strictly** in the target language;
  - native-language tokens, meta-questions about the bot, greetings and pure chit-chat produce an empty candidate list.
- Optional cheap post-filter after the LLM (reject candidates that contain characters belonging to the native language script when `target_lang` is Latin-script).
- Concrete regression scenarios that must pass on the production model (and on the local Gemma backend).
- Spec delta for the existing `telegram-bot` / content-generation contracts.

**Out of scope:**
- Separate classifier model or two-step LLM call (keep single extraction call for cost).
- Changing the add-flow UI or SRS behaviour.
- Voice / image extraction (image prompt can stay as-is for this change).

## Success criteria

- The production dialogue above yields the English phrase as a candidate (or at least does not yield Russian garbage).
- Mixed-language meta messages never produce native-language fronts.
- Non-learning text ("hi", "thanks", "how are you") still returns empty candidates.
- Existing green tests continue to pass; new regression tests cover the reported cases.
- Engineers can implement from the design + tasks without further clarification.

## Observed in production

Model: production default (`gpt-5.6-luna`).  
User native language: Russian. Target language: English.
