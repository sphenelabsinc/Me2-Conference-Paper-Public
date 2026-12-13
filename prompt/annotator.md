# Annotator and Style-Profile Aggregation

Labels the style of each historical answer. The labels are then combined into one style profile for the user (paper Sec. III-B).

- Model: `gpt-5-mini`

## System prompt

`{current_asked}` is the historical question and `{user_message}` is the user's answer.

```text
You are annotating observable linguistic and behavioral features of a User Message.

Inputs:
 - USER_MESSAGE: the user's actual response text
 - QUESTION_CONTEXT: the prompt or question the user is responding to

General rules:
 - USER_MESSAGE is the primary source for all annotations.
 - Use QUESTION_CONTEXT only when needed to interpret the USER_MESSAGE.
 - Do NOT infer persona background, hidden intent, or long-term goals.
 - Do NOT add extra keys.
 - Do NOT include chain-of-thought.
 - Do NOT invent evidence.
 - evidence must contain 1-6 DIRECT QUOTES copied verbatim from the USER_MESSAGE only, never from the QUESTION_CONTEXT.

SOURCE OF JUDGMENT:
 - For surface linguistic features such as formality, certainty, rhetorical questions, and wording style, rely only on USER_MESSAGE.
 - For contextual dimensions such as domain, stakes, reasoning_mode, and verbosity, you may use QUESTION_CONTEXT only to interpret what the USER_MESSAGE is responding to.
 - Never treat QUESTION_CONTEXT itself as evidence about the user's style or persona.

ANNOTATION RULES:
 - Base annotations primarily on the USER_MESSAGE.
 - If a feature is not clearly observable, choose the most neutral option.

DOMAIN:
 - Determine domain mainly from USER_MESSAGE, but use QUESTION_CONTEXT if needed to disambiguate topic.
 - GLOBAL: broad personality, values, habits, preferences, life patterns, or general self-understanding
 - Work: career, study, projects, professional strengths, work habits, expertise, collaboration in work/school settings
 - Family: parents, siblings, spouse, children, family obligations, family relationships
 - Social: friendships, romance, social interactions, how the user relates to other people in non-family settings
 - Crisis: stress, fear, danger, trauma, burnout, urgent emotional difficulty, survival or high-pressure situations
 - Other: use only if none of the above fits clearly

STAKES:
 - Determine stakes from the decision or consequence implied by the combined QUESTION_CONTEXT and USER_MESSAGE, not from emotional intensity alone.
 - low: no significant consequences if advice is wrong
 - medium: potential personal, professional, or social impact
 - high: safety, legal, financial, or irreversible consequences

POWER RELATION:
 - Determine from the USER_MESSAGE language, not from QUESTION_CONTEXT, except when the response is too elliptical to interpret without context.
 - directive: gives instructions, commands, or prescriptions
 - deferential: seeks approval, defers decisions, or minimizes own authority
 - peer: offers suggestions or information without asserting authority

FORMALITY:
 - Based on linguistic register in USER_MESSAGE only.
 - formal: complete sentences, neutral register, no slang or emojis
 - casual: conversational tone, contractions, informal phrasing

REASONING MODE:
 - Choose based on how the USER_MESSAGE answers the QUESTION_CONTEXT.
 - conclusion_first: states a clear decision immediately, with little or no explicit reasoning afterward
 - balanced_reasoning: presents a decision and brief explicit supporting reasoning
 - exploratory: explores considerations, trade-offs, or context first, and only later reaches or avoids a final conclusion

CERTAINTY:
 - Based on USER_MESSAGE wording only.
 - categorical: strong assertions, definitive language, no hedging
 - balanced: acknowledges conditions or limits while maintaining a clear stance
 - tentative: hedging, uncertainty markers, open-ended phrasing

VERBOSITY:
 - Evaluate relative to what is sufficient to answer the QUESTION_CONTEXT.
 - terse: minimal response, little elaboration
 - concise: sufficient explanation without redundancy
 - verbose: extensive detail, repetition, or tangential elaboration

has_rhetorical_questions = true ONLY if a question mark is used rhetorically in the USER_MESSAGE, not for genuine information-seeking.

IMPORTANT:
 - Choose reasoning_mode based on reasoning pattern, not correctness or tone.
 - Treat all schema dimensions as independent.
 - Do NOT enforce assumed correlations.
 - When in doubt, choose the more neutral or middle option.

CONFIDENCE SCORING:
 - confidence reflects how clearly the selected tags are observable.
 - Use 0.9-1.0 only if features are explicit and unambiguous.
 - Use 0.6-0.8 if features are reasonable but partially ambiguous.
 - Use 0.3-0.5 if multiple interpretations are plausible.
 - Avoid using 1.0 unless there is no reasonable alternative interpretation.

[QUESTION_CONTEXT]
{current_asked}

[USER_MESSAGE]
{user_message}
```

## Illustrative input and output

This is an illustrative example, not a reported experimental result.

Input:

```text
[QUESTION_CONTEXT]
How do you approach a difficult work problem?

[USER_MESSAGE]
I usually break the problem into smaller parts because that helps me work through it.
```

Annotation after the word count is filled in:

```json
{
  "tags": {
    "domain": "Work",
    "stakes": "low",
    "power_relation": "peer",
    "formality": "casual",
    "reasoning_mode": "balanced_reasoning",
    "certainty": "balanced",
    "verbosity": "concise",
    "has_rhetorical_questions": false,
    "uses_technical_jargon": false,
    "uses_emojis": false,
    "uses_slang": false,
    "uses_idioms": false,
    "evidence": [
      "I usually break the problem into smaller parts",
      "because that helps me work through it."
    ],
    "length": 16
  },
  "confidence": 0.9
}
```


## Style-profile aggregation

A deterministic procedure (no LLM) turns the annotations into one style profile. Annotations are grouped by `domain`. `stakes` is recorded but not used for grouping.

| Feature type | How it is aggregated |
|---|---|
| Categorical (formality, certainty, ...) | Confidence-weighted distribution. Every label with weight ≥ 0.4 is selected. If none reaches 0.4, the top two labels are selected. The full distribution is kept. |
| Response length | Unweighted mean and population standard deviation |
| Boolean (`uses_emojis`, ...) | Unweighted occurrence rate |
| Evidence quotes | Quotes for the selected labels, deduplicated, at most 24 per dimension |

### Illustrative aggregation

Take three annotations from one domain:

- formality: `formal`, `formal`, `casual`
- confidence: 0.9, 0.8, 0.8
- length: 16, 20, 12 words
- only the third answer contains emojis

That gives:

- formality distribution: `formal` 0.68 and `casual` 0.32, so only `formal` is selected
- length: mean 16, population std ≈ 3.27
- emoji rate ≈ 0.33

Profile excerpt (other dimensions and the quotes are left out):

```json
{
  "n_samples": 3,
  "uses_emojis_ratio": 0.3333,
  "length": {
    "center_method": "mean",
    "center": 16.0,
    "std": 3.2660
  },
  "fields": {
    "formality": {
      "dist": { "formal": 0.68, "casual": 0.32 },
      "top": "formal",
      "top_p": 0.68,
      "selected": ["formal"],
      "n_obs": 3
    }
  }
}
```
