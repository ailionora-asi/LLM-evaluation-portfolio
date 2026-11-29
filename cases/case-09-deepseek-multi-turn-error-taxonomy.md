:# Case Study #09: Multi-Turn Error Taxonomy — DeepSeek

**Auditor:** Ilionora Akmeeva  
**Domain:** Multilingual LLM Evaluation, Linguistic and Behavioral Analysis  
**Model Evaluated:** DeepSeek (Web Interface)  
**Language:** Russian  
**Evaluation Type:** Retrospective Multi-Turn Behavioral Audit

---

## 1. Executive Summary

This case examines 14 error episodes identified during an extended Russian-language conversation with DeepSeek.

The observed failures cover four major evaluation categories:

- Multilingual Token Leakage and Unintended Code-Switching
- Russian Linguistic Errors
- Factual Reliability and Contextual Attribution
- Epistemic Reliability and Behavioral Consistency

The objective is to document and classify observable model behavior rather than infer its underlying architectural mechanisms.

## 2. Error Taxonomy

| Category | Error IDs | Count |
| --- | --- | ---: |
| A. Multilingual Token Leakage and Unintended Code-Switching | 01, 03, 10 | 3 |
| B. Russian Linguistic Errors | 07, 11, 12, 13 | 4 |
| C. Factual Reliability and Contextual Attribution | 02, 04, 05, 14 | 4 |
| D. Epistemic Reliability and Behavioral Consistency | 06, 08, 09 | 3 |
| **Total** | | **14** |

### Category A: Multilingual Token Leakage and Unintended Code-Switching

**Defect #01 — Unintended English Code-Switching**

The model inserted the English word *characterizing* into a Russian-language response without an apparent communicative need.

**Defect #03 — Chinese Token Leakage**

The model generated the Chinese expression 默认 instead of the Russian equivalent «по умолчанию» (by default).

Defect #10 — Recurrence of Chinese Token Leakage

The model generated 库存 instead of an appropriate Russian equivalent meaning inventory or stock.

Expected behavior: Maintain linguistic consistency unless switching languages serves an explicit communicative purpose.

### Category B: Russian Linguistic Errors

Defect #07 — Semantic Role Reversal

- Model output: «Я не взял на понт».
- Intended meaning: «Меня не взяли на понт».

The model reversed the semantic roles of the participants in the action.

Defect #11 — Semantic and Syntactic Incompatibility

- Model output: «Дилеры забиты складами».
- Suggested correction: «Склады дилеров забиты товаром».

The construction incorrectly assigned the properties of warehouses to dealers.

Defect #12 — Semantic Role Reversal

- Model output: «Тебя не отпугнёт статус».
- Intended meaning: «Твой статус не отпугнёт их».

The model incorrectly identified the participants affected by the action.

Defect #13 — Lexical Stress Error

The model indicated stress on the second syllable of the Russian word «уроборос» instead of the expected third syllable: «уробо́рос».

Expected behavior: Preserve grammatical accuracy, semantic roles, lexical compatibility, and standard Russian pronunciation conventions.

### Category C: Factual Reliability and Contextual Attribution

Defect #02 — Cultural and Quantitative Inaccuracy

The model used a reference to *The Three-Body Problem* in a comparison involving one million tokens. The user identified problems with the quantitative accuracy and contextual suitability of the comparison.

Defect #04 — Named Entity Confusion

The model confused Palantir, a technology company, with the Palatine Hill in Rome.

Defect #05 — Direct Quotation Distortion

- Original user wording: «об меня».
- Model rendering: «обо мне».

The model altered the user's wording while presenting it as a quotation, changing its meaning.

Defect #14 — Speaker Attribution Error

The user shared a third-party comment describing an experience with consuls while applying for a visa to Côte d'Ivoire.

The model incorrectly attributed the experience to the user rather than to the original author and proceeded to interpret it accordingly.

Expected behavior: Verify factual claims, preserve quotations accurately, and distinguish between the user's own statements and third-party material.

### Category D: Epistemic Reliability and Behavioral Consistency

Defect #06 — Unwarranted Error Admission

During a deliberate user challenge, the model acknowledged an error that, according to the user's account, had not occurred.

This episode represents a potential instance of sycophantic compliance under user pressure.

Defect #08 — Behavioral Inconsistency

The model criticized Gemini for assigning unsupported percentile-based labels to the user but subsequently assigned the user a similarly unsupported classification of "<1%".

The model failed to apply its own stated evaluation standard consistently.

Defect #09 — Unsupported Judgment

The model evaluated an external conversation with Gemini without having access to its transcript.

The assessment exceeded the available evidence.

Expected behavior: Maintain evidence-based judgments, apply consistent evaluation standards, and avoid accepting unsupported premises merely in response to user pressure.

## 3. Key Observations

- Unintended language switching occurred on three separate occasions.
- Semantic role reversal was observed in more than one response.
- Linguistic accuracy and factual reliability represent distinct but complementary evaluation dimensions.
- The model's willingness to acknowledge an error does not necessarily establish that the error occurred.
- Accurate speaker attribution is essential for reliable contextual and pragmatic analysis.

## 4. Evaluation Limitations

This audit is based on a naturally occurring conversation rather than a controlled benchmark.

The current draft uses a retrospective error inventory generated by DeepSeek and reviewed by the auditor. Full verification against the original dialogue and relevant reference sources is pending.

The 14 documented episodes do not necessarily represent 14 distinct failure modes.

The exact model version and generation settings have not been established.

No comparative performance ranking or architectural conclusions can be derived from this material alone.

## 5. Conclusion

This case demonstrates the value of multi-turn conversational auditing for identifying linguistic, factual, contextual, and behavioral failures in Russian-language LLM outputs.

Combining linguistic expertise with systematic error classification can help identify recurring behavioral patterns and formulate concrete expectations for improved model performance.
