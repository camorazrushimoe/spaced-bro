## ADDED Requirements

### Requirement: Extraction language purity
Every candidate `front` returned by text extraction SHALL be written in the user's current `target_lang`. Native-language tokens MUST never appear as fronts.

#### Scenario: Cyrillic rejection when target is English
- **WHEN** `target_lang` is a Latin-script language (en, de, es, …) and the model returns a front containing Cyrillic characters
- **THEN** that candidate is discarded before it reaches the user

### Requirement: Prefer full phrases
When the user sends a multi-word phrase or short sentence in the target language that is intended for learning, the extraction step SHOULD return the full phrase as a single candidate rather than splitting it into isolated words, unless the isolated words are clearly more useful.
