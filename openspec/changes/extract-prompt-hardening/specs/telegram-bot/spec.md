## MODIFIED Requirements

### Requirement: Non-learning text
When text is not a learning request (greeting, thanks, off-topic chat, meta-question about the bot itself),
the bot SHALL reply briefly and point the user to send a word/photo or start a review — and MUST NOT create learning candidates.

#### Scenario: Greeting
- **WHEN** the user sends "hi" / "thanks"
- **THEN** short ack without Add buttons for vocab candidates

#### Scenario: Meta-question about previous add
- **WHEN** the user sends a message that is primarily a question about whether something was added (e.g. "ты добавил в изучение?") possibly mixed with target-language text
- **THEN** the bot MUST NOT return native-language tokens as candidates; only genuine target-language vocabulary may appear

### Requirement: Learning text and images
Extract up to 1–3 candidates with Add/Skip. Images via vision model; unusable image → short message.

#### Scenario: Plain target-language phrase
- **WHEN** the user sends a complete phrase or short sentence written in the target language (e.g. "I'll tackle the bugs") and the message is not a greeting or pure chit-chat
- **THEN** the bot SHALL treat it as a learning request and offer at least one candidate whose front is that phrase (or a natural sub-phrase of it)

#### Scenario: Mixed-language message
- **WHEN** the user message contains both target-language vocabulary and native-language text
- **THEN** candidates SHALL contain only target-language fronts; native-language fragments MUST be ignored

#### Scenario: Native-language only (target = en)
- **WHEN** the user sends a message written entirely in the native language and it contains no target-language vocabulary
- **THEN** the candidate list SHALL be empty
