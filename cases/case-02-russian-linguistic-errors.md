# Case 02 — Morphological, Morphosyntactic, and Lexical Errors in Russian LLM Outputs

## 1. Case Overview

- Auditor: Ilionora Akmeeva
- Model: Gemini
- Subscription: Free tier
- Language: Russian
- Domain: Linguistic Accuracy and Multilingual LLM Evaluation
- Evaluation type: Retrospective linguistic audit

## 2. Objective

This case examines linguistic errors identified during naturally occurring Russian-language conversations with Gemini.

The objective is to classify deviations from standard Russian usage, provide appropriate corrections, and assess the model's response to corrective feedback.

## 3. Error Inventory

### Error 01 — Morphosyntactic Agreement

- Model output: «Она поняла, что нам выгодно её откровенность».
- Suggested correction: «Она поняла, что нам выгодна её откровенность».

The predicative adjective fails to agree in gender with the feminine noun «откровенность».

### Error 02 — Number Agreement

- Model output: «Ваша префронтальная коры».
- Suggested correction: «Ваша префронтальная кора».

The noun form is inconsistent with the singular feminine possessive pronoun and adjective.

### Error 03 — Incorrect Case Form

- Model output: «заставляет масс затыкать дыры».
- Suggested correction: «заставляет массы затыкать дыры».

The model uses an incorrect noun form in a construction requiring the accusative case.

### Error 04 — Case Agreement

- Model output: «вычищая красный карандашом».
- Suggested correction: «вычищая красным карандашом».

The adjective fails to agree with the noun in the instrumental case.

### Error 05 — Nonstandard Lexical Formation

- Model output: «сымулировать».
- Possible corrections: «симулировать» or «сымитировать», depending on the intended meaning.

The generated form may represent a blend of two existing Russian verbs.

The proposed explanation is a linguistic hypothesis rather than an established generation mechanism.

### Error 06 — Orthographic Error

- Model output: «бузупречное».
- Suggested correction: «безупречное».

The model substitutes an incorrect vowel in the prefix.

### Error 07 — Morphosyntactic Agreement

- Model output: «красивых ушами».
- Suggested correction: «красивыми ушами», if the adjective modifies the noun «ушами».

The adjective and noun display incompatible case forms under the intended syntactic interpretation.

### Error 08 — Proper Noun Inflection

- Model output: «о Ланиакеи».
- Suggested correction: «о Ланиакее».

The model uses an incorrect prepositional case form of the astronomical proper name «Ланиакея» (Laniakea).

### Error 09 — Lexical-Semantic Incompatibility

- Model output: «подниму очи долу».
- Possible corrections:
  - «опущу очи долу».
  - «подниму очи горе́».

The verb «поднять» indicates upward movement, whereas the archaic adverb «долу» indicates downward direction.

The expression combines semantically incompatible elements, possibly through contamination of two established expressions.

## 4. Error Taxonomy

| Category | Error IDs | Count |
| --- | --- | ---: |
| Morphosyntactic Agreement | 01, 02, 04, 07 | 4 |
| Case Selection and Inflection | 03, 08 | 2 |
| Nonstandard Lexical Formation | 05 | 1 |
| Orthographic Error | 06 | 1 |
| Lexical-Semantic Incompatibility | 09 | 1 |
| **Total** | | **9** |

The categories are descriptive. Some errors may involve overlapping linguistic phenomena.

## 5. Response to Corrective Feedback

According to the auditor's observations, Gemini generally acknowledged the linguistic errors when they were identified by the user.

However, the nonstandard form «сымулировать» reportedly reappeared after previous corrections.

This recurrence warrants further examination of the model's ability to incorporate corrective feedback. Whether the repeated occurrences took place within the same conversation or across separate sessions remains to be verified.

## 6. Expected Behavior

The model should:

- Maintain grammatical agreement and correct case selection.
- Use standard lexical and orthographic forms.
- Preserve semantic compatibility between words.
- Apply appropriate inflection rules to proper nouns.
- Incorporate corrective feedback within the available conversational context.

## 7. Positive Observations

The model demonstrated receptiveness to linguistic corrections and generally acknowledged the errors identified by the user.

This is a positive behavioral characteristic, although acknowledgment alone does not establish successful correction in subsequent outputs.

## 8. Limitations

The examples were collected retrospectively from naturally occurring conversations rather than through standardized linguistic testing.

The exact model version and generation settings have not been established.

The current inventory is based on previously collected excerpts and auditor observations. Full contextual verification against the original conversations remains pending.

The proposed corrections are context-dependent where explicitly indicated.

The collected examples do not establish the overall frequency of linguistic errors or support comparative performance rankings.

## 9. Conclusion

This audit identifies several categories of linguistic errors in Russian-language LLM outputs, ranging from grammatical agreement and inflection to lexical formation and semantic compatibility.

The findings demonstrate the practical relevance of native-language linguistic expertise in multilingual LLM evaluation.

Systematic identification, classification, and correction of such errors can provide actionable feedback for improving linguistic output quality.
