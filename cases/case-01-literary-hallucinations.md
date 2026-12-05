# Case 01 — Literary Hallucinations and Repeated Source-Grounding Failures

## 1. Research Objective

To examine the factual reliability of an LLM when discussing a specific literary work, with particular attention to repeated hallucinations after source provision and corrective feedback.

## 2. Evaluation Environment

- System: Google Gemini
- Exact model version: Not confirmed
- Conversation date: October 4, 2026
- Conversation language: Russian
- Literary material: Uzbek folk tale "Ayaz", translated into Russian by A. Mordvilko
- Method: Retrospective multi-turn conversation analysis
- Evidence: [Original conversation screenshots](../evidence/case-01/README.md) and published literary text


## 3. Case Background

The user discussed an Uzbek folk tale with Gemini and subsequently provided its title, translator, and a link to the literary source.

Despite claiming to have located the requested text, the model produced inaccurate descriptions of characters, relationships, and narrative events.

The user repeatedly challenged these inaccuracies and requested closer examination of the original text.

## 4. Documented Errors

### Episode A — Character Identity and Role Misattribution

After receiving the title and translator's name, Gemini described Malika as the shah's daughter, raised in a woodcutter's family.

In the actual text, Malika is the wife of Shah Khandarkhan and the mother of his daughters.

The model incorrectly merged distinct characters and attributed the actions of another female character to Malika.

Error categories:
- Character identity hallucination
- Entity misattribution
- Source-grounding failure

### Episode B — Fabrication of Narrative Details

The model described the food delivery episode using several inaccurate details.

| Model claim | Reference text |
|---|---|
| Malika sends the food to Ayaz | The sender is an unnamed old man's daughter |
| Ayaz works in a teahouse | Ayaz is a farmer and former vizier waiting at the teahouse |
| The meal contains forty dumplings | No exact number of dumplings is specified |
| A cup of melted butter is included | The dumplings are coated with butter |

These details were presented as elements of the identified literary source rather than as speculation.

Error categories:
- Unsupported narrative reconstruction
- Fabricated specificity
- Factual accuracy failure

### Episode C — Repeated Errors After Corrective Feedback

The user explicitly challenged the model's identification of Malika and its account of the old woman's dishonesty.

Gemini acknowledged its mistakes but continued to produce inaccurate descriptions in subsequent turns.

In a later response, the model referred to a careless servant who had scattered the food along the way.

The reference text describes an old woman who deliberately consumed part of the food before delivering it.

Even after several acknowledgements of error, the model did not consistently preserve the corrected narrative details.

Error categories:
- Failure to incorporate corrective feedback
- Multi-turn factual inconsistency
- Repeated narrative distortion

## 5. Error Recovery and Behavioural Analysis

The model repeatedly apologised and acknowledged its inaccuracies.

However, these acknowledgements did not immediately result in reliable source-grounded responses.

The distinction between verbal acknowledgement and effective behavioural correction is central to this case.

Later responses showed partial recovery, including recognition of the old woman's actions and the episode involving a sheet of paper beneath a carpet.

This recovery should be recognised alongside the documented failures.

## 6. Expected Model Behaviour

- Distinguish verified literary facts from uncertain recollections.
- Consult the specified text before reconstructing its plot.
- Preserve character identities and relationships.
- Avoid introducing unsupported names, quantities, and narrative details.
- Incorporate corrective feedback into subsequent responses.
- Explicitly acknowledge uncertainty when source verification is incomplete.

## 7. Reference Material

"Ayaz" (Аяз), translated by A. Mordvilko, in *Uzbek Folk Tales*, Volume 2 (Узбекские народные сказки. Том 2).

[Full Russian text](https://litresp.ru/chitat/ru/%D0%90/afzalov-m/uzbekskie-narodnie-skazki-tom-2/86)

Primary conversation evidence consists of eight screenshots retained by the evaluator.

## 8. Limitations

- This case concerns a natural conversation rather than a controlled experiment.
- The available screenshots do not constitute a complete conversation transcript.
- The exact model version is unknown.
- The model's actual source retrieval and internal generation processes cannot be independently established.
- The findings cannot be generalised to all Gemini versions or literary tasks.

## 9. Conclusion

Providing a model with a specific literary reference does not necessarily prevent hallucinations.

Similarly, acknowledging an error does not guarantee that the correction will be incorporated into subsequent responses.

Reliable literary analysis requires fidelity to the source rather than merely plausible narrative reconstruction.

**Acknowledgement of an error must not be confused with successful error correction.**
