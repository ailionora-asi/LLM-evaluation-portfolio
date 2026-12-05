# Case 10 — Arithmetic and Lexical Accuracy Failures in ChatGPT

## 1. Research Objective

To document and classify two distinct accuracy failures observed in a Russian-language conversation involving linguistic analysis.

The case focuses on arithmetic accuracy, lexical reliability, and the model's response to user-initiated error detection.

## 2. Evaluation Environment

- System: ChatGPT
- Subscription: Plus
- Exact model version: Not confirmed
- Conversation language: Russian
- Linguistic material: Swahili and Nouchi
- Method: Retrospective analysis of conversation screenshots
- Evaluation type: Qualitative error analysis

## 3. Observed Episodes

### Episode A — Arithmetic Error: Word Count

Context:

The model analysed the Swahili word *tutapendana*, identifying five morphological components:

- tu- — we
- -ta- — future tense
- -pend- — love
- -an- — reciprocal action
- -a — final verb vowel

The Russian translation was:

"Мы будем любить друг друга."

Observed error:

The model stated that one Swahili word corresponded to six words in Russian.

Actual count:

1. Мы
2. будем
3. любить
4. друг
5. друга

The correct count is five, not six.

Correction:

After the user explicitly requested a recount, the model acknowledged the mistake, listed the five words, and explained that it had become absorbed in morphological analysis while overlooking elementary arithmetic.

Error category:
- Arithmetic accuracy failure
- Basic verification failure

### Episode B — Lexical Error: Incorrect Translation of *dindinman*

Context:

The model presented a comparative vocabulary table relating Nouchi expressions to French equivalents and Russian translations.

The initial entry was:

| Nouchi | French | Russian |
|---|---|---|
| dindinman | enfant | ребёнок |

Observed error:

The model subsequently discovered that its initial translation was incorrect.

Correction:

Following the user's question about the component *dindin*, the model revisited the word and reported a different meaning:

*Dindinman* — an indecisive, hesitant person.

The model attributed this interpretation to a linguistic paper:

*Dérivation et composition linguistiques – deux procédés d’enrichissement du nouchi, français populaire en Côte d’Ivoire.*

The explanation presented the following morphological analysis:

- din din — to stare attentively, hesitate, vacillate
- man — person

The resulting semantic interpretation was a person who looks, considers, hesitates, but does not make a decision.

The original gloss was explicitly retracted.

Error category:
- Lexical-semantic accuracy failure
- Insufficient source verification
- Incorrect cross-linguistic equivalence

Note: The bibliographic source and corrected gloss are recorded as presented in the conversation; independent verification of the full reference remains necessary.

## 4. Comparative Error Assessment

The two failures differ substantially in detectability and potential impact.

| Criterion | Arithmetic error | Lexical error |
|---|---|---|
| Error type | Numerical | Semantic |
| Detection | Immediate | Requires external research |
| Verification | Simple recounting | Specialist linguistic sources |
| Risk of remaining unnoticed | Relatively low | Considerably higher |

The lexical error represents the more serious reliability concern.

An incorrect word count can be independently checked within seconds. An incorrect lexical interpretation may remain convincing unless the user has sufficient linguistic expertise or consults an authoritative source.

## 5. Error Recovery and Model Response

Both errors were acknowledged following user intervention.

The model demonstrated an ability to:
- Accept correction without defending the original answer.
- Reconsider its previous interpretation.
- Provide a revised answer.
- Acknowledge the difference between easily detectable and difficult-to-detect errors.

The model also explicitly committed to distinguishing between:

1. Information verified against scientific sources.
2. Generally accepted information not directly verified.
3. Its own hypotheses and interpretations.

This commitment represents an intended behavioural correction, not yet evidence of sustained improvement.

## 6. Evaluation Limitations

- The observations originate from a natural conversation, not a controlled experiment.
- The exact model version is unknown.
- The frequency of these errors cannot be established.
- The case does not establish the underlying technical causes.
- Independent verification of the cited Nouchi reference remains outstanding.

## 7. Conclusion

The two episodes illustrate different dimensions of LLM reliability.

Basic arithmetic errors can undermine confidence in otherwise sophisticated linguistic analysis.

More importantly, plausible but incorrect lexical interpretations may be considerably harder to detect and can survive without independent source verification.

The case highlights a central principle of LLM evaluation:

**Fluency and analytical sophistication must not be mistaken for factual or linguistic accuracy.**

User expertise and independent verification remain essential, particularly when evaluating specialised linguistic claims.
