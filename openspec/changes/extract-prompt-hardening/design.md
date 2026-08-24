# Design: Extract Prompt Hardening

## Problem statement (production)

| Input | Current behaviour | Desired behaviour |
|-------|-------------------|-------------------|
| `I'll tackle the bugs` | empty candidates → non-learning ack | 1 candidate: front = `I'll tackle the bugs` (or the most natural phrase form) |
| `I'll tackle the bugs - ты добавил в изучение?` | candidates include Russian fragments (`тк`, `ты`, …) | only English fronts; Russian meta-text ignored |
| `hi` / `thanks` / `how are you` | empty (correct) | empty (unchanged) |
| pure Russian text when target=en | sometimes returns Russian fronts | empty or only any embedded English tokens |

## Root cause

The current system prompt in `src/spacedbro/bot/services.py`:

```text
You are the extraction step of a language-learning flashcard bot.
The user is learning {target_lang} (native language {native_lang}).
Given the user's message, decide whether it is a request to learn
vocabulary (a word, phrase, or text with extractable vocabulary).
If it is, return 1 to {max} candidates: each candidate is the exact
target-language word or short phrase (front) plus an optional brief
context (...).
Do NOT translate; front must stay in the target language.
If the message is a greeting, thanks, small talk, or anything with no
learnable vocabulary, return an empty candidates list.
```

Weaknesses:
1. "request to learn vocabulary" is interpreted too narrowly by the model — a bare English sentence is often treated as ordinary speech.
2. "front must stay in the target language" is soft advice; the model still emits native-language tokens when they dominate the message.
3. No explicit instruction about meta-questions ("ты добавил в изучение?") or mixed-language input.

## Proposed system prompt (normative for implementation)

```text
You are the extraction step of a language-learning flashcard bot.
The user is learning {target_lang} (their native language is {native_lang}).

Task: from the user's message extract 0 to {max} vocabulary items they may want to remember.

Hard rules:
1. A candidate "front" MUST be written entirely in the TARGET language ({target_lang}).
   Never return a front that contains words or characters from the user's native language ({native_lang}) or any other language.
2. Prefer complete meaningful phrases over isolated words when the user wrote a full phrase or sentence in {target_lang}.
3. If the message is clearly a phrase / sentence / word the user wants to learn (even if it looks like ordinary speech), treat it as a learning request and extract it.
4. If the message is a greeting, thanks, pure small talk, a meta-question about the bot itself, or contains no learnable {target_lang} vocabulary — return an empty candidates list.
5. When the message mixes {target_lang} and {native_lang}, extract ONLY the {target_lang} parts. Ignore the native-language parts completely.
6. Do not invent, translate or paraphrase. Extract only what is already written in {target_lang}.

Return JSON matching the schema. Empty list is a valid and expected answer for non-learning messages.
```

Temperature stays `0.0`. Schema unchanged.

## Optional safety net (recommended)

After the LLM returns candidates, apply a cheap deterministic filter:

- If `target_lang` is a Latin-script language (`en`, `de`, `es`, `fr`, `it`, `pt`, `nl`, …) and a candidate `front` contains any Cyrillic character (U+0400–U+04FF) → drop that candidate.
- Symmetric rule can be added later for other script pairs; for MVP only the Russian↔English pair that we observed is required.

This filter is defence-in-depth; the prompt is the primary contract.

## Few-shot examples (optional but useful)

If the implementation wants to strengthen the prompt further, the following user/assistant pairs may be appended (or put into the system message as examples):

```
User: I'll tackle the bugs
→ {"candidates": [{"front": "I'll tackle the bugs", "context": null}]}

User: I'll tackle the bugs - ты добавил в изучение?
→ {"candidates": [{"front": "I'll tackle the bugs", "context": null}]}

User: hi how are you
→ {"candidates": []}

User: serendipity
→ {"candidates": [{"front": "serendipity", "context": null}]}

User: ты добавил слово?
→ {"candidates": []}
```

## Affected code surface

- `src/spacedbro/bot/services.py` — `_EXTRACT_SYSTEM` constant and (optionally) a small post-filter helper.
- Tests in `tests/test_services.py` and/or a new focused test module that asserts the regression cases against a stub that returns the production-style bad output (to verify the filter) and against the real prompt shape.

No changes to handlers, repositories, SRS or UI copy are required.

## Risks & non-goals

- Over-aggressive extraction of every English sentence the user writes is acceptable for MVP; the user can always Skip.
- We deliberately keep a single LLM call. A two-step "classify then extract" design is out of scope.
- Image extraction prompt is left untouched in this change.
