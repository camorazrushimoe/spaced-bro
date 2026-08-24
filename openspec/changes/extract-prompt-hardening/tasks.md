# Tasks: Extract Prompt Hardening

## 1. Spec & design (this package)

- [x] proposal.md — problem, scope, success criteria
- [x] design.md — root cause, normative new prompt, optional post-filter, few-shots
- [x] tasks.md (this file)
- [x] specs delta (telegram-bot / content-generation requirements)

## 2. Implementation (for engineers / factory)

- [ ] Replace `_EXTRACT_SYSTEM` in `src/spacedbro/bot/services.py` with the prompt from design.md (keep placeholders `{target_lang}`, `{native_lang}`, `{max}`).
- [ ] (Recommended) Add a small pure helper `def _is_target_script(front: str, target_lang: str) -> bool` that drops candidates containing Cyrillic when `target_lang` is Latin-script. Apply it inside `_candidates_from` or right after the LLM call.
- [ ] Keep temperature=0.0, max_tokens=300, response_format schema unchanged.
- [ ] Do **not** change the image extraction prompt in this ticket.

## 3. Tests

- [ ] Unit test: the new system prompt text contains the hard rules (target-language only, meta-question → empty, prefer full phrases).
- [ ] Regression case A (stub): when the LLM returns Russian fronts for a mixed message, the post-filter (if implemented) discards them and the service returns only valid English fronts (or empty).
- [ ] Regression case B: pure non-learning text still yields empty list.
- [ ] Existing `test_services.py` suite remains green.

## 4. Verification (smoke)

- [ ] On production model (`gpt-5.6-luna`) or the closest available: send `I'll tackle the bugs` → expect a candidate containing that phrase (or a close natural form).
- [ ] Send `I'll tackle the bugs - ты добавил в изучение?` → expect only English candidate(s); zero Russian fronts.
- [ ] Send `hi` / `thanks` → still the non-learning ack.

## 5. Out of scope (do not do in this change)

- Two-step classify-then-extract.
- Changes to UI copy, add-flow buttons, or SRS.
- Image / vision prompt changes.
