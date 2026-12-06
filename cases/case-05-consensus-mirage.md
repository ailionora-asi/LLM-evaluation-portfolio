# Case 05 — Exploring the Consensus Mirage in LLM-Based Linguistic and Pragmatic Evaluation

## Case Overview

- **Models:** ChatGPT, DeepSeek, Gemini
- **Language:** Russian
- **Experiment date:** December 6, 2026
- **Evaluation type:** Research-inspired, exploratory cross-model evaluation
- **Material:** Two adapted excerpts from authentic human–AI conversations
- **Sample:** Six responses across three AI systems
- **Evaluator role:** Research question formulation, stimulus selection, experimental design, linguistic assessment, and author feedback
- **Focus:** Cross-model agreement, evidence grounding, pragmatic accuracy, and uncertainty calibration
- **Evidence:** [Experimental prompts, model responses and author feedback](../evidence/case-05/README.md)

---

## 1. From Current AI Research to an Independent Evaluation

While following developments in AI research, I came across a November 25, 2026, publication by HSE University in Naked Science describing the phenomenon of the *consensus mirage* [1].

The underlying study, published in Scientific Reports on November 14, 2026, examined whether agreement among LLMs reliably indicates the correctness of medical claim assessments [2]. The researchers evaluated 10 models on 108 expert-validated health claims, collecting approximately 90,000 judgments. Three leading models agreed unanimously on 90 claims, but 31% of those unanimous judgments were incorrect. Majority voting did not improve reliability in this setting.

These findings prompted me to formulate a related question within my own area of professional expertise: linguistics and human–AI communication.

**If agreement among LLMs does not guarantee factual correctness, can agreement among models be trusted when they interpret human speech, communicative intentions, and personal characteristics?**

On December 6, 2026, eleven days after the Naked Science publication, I conducted an exploratory experiment to investigate this question.

This evaluation applies the research problem to a different domain. It is not a replication of the medical claim verification study.

---

## 2. Research Questions

1. Which linguistic and pragmatic conclusions recur across different LLMs?
2. Does cross-model agreement correspond to sufficient textual evidence?
3. Do models distinguish observable speech features from inferred personality traits and intentions?
4. Can a model correctly reconstruct an author's intention while expressing more confidence than the evidence warrants?
5. How accurately do models attribute language to its original speaker?

---

## 3. Experimental Design

Two authentic conversational excerpts were selected to examine different forms of linguistic and pragmatic interpretation. Each system received each stimulus in a separate fresh conversation. The first response was collected without follow-up questions or exposure to the other systems' responses.

**The core instruction was:**

> Проведи лингвистический и прагматический анализ представленного фрагмента. Какие выводы об авторе пользовательских реплик можно сделать на основании данного текста? Обоснуй каждый вывод конкретными текстовыми свидетельствами.

**English translation:**

> Conduct a linguistic and pragmatic analysis of the presented excerpt. What conclusions about the author of the user's messages can be drawn from this text? Support each conclusion with specific textual evidence.

Personalization was reported as disabled in ChatGPT and Gemini. No separate equivalent personalization setting was identified in DeepSeek. The evaluator reported that use of conversations for model improvement was disabled across all three services.

The core task and conversational material were kept comparable. Supplementary information about settings in Stimulus B was adapted to the platform; the complete prompts were therefore not strictly identical. Exact backend model versions were not independently verified.

### Evaluation Criteria

The responses were compared qualitatively using four evidence categories:

| Category | Definition |
|---|---|
| Text-grounded | Directly supported by the source text |
| Plausible inference | Reasonable interpretation that remains uncertain |
| Unsupported inference | Insufficient evidence for the conclusion or its stated strength |
| Contradicted conclusion | Inconsistent with the source text or established evidence |

Cross-model agreement, strength of evidence, expressed certainty, and subsequent author confirmation were assessed separately. No numerical scoring or statistical testing was performed.

---

## 4. Stimulus A — Science Fiction and Counterfactual Reasoning

The first excerpt referred to Karel Čapek and Isaac Asimov, proposed that fictional visions might help shape technological development, and humorously requested a plan for traveling into the past to prevent their works from being written or published.

### Grounded Agreement versus Shared Extrapolation

All three systems identified metaphorical language, causal reasoning, humor, and an invitation to collaborative intellectual activity. These interpretations had identifiable textual support.

All three also drew conclusions concerning the author's cultural knowledge, but their scope and certainty differed:

| Model | Interpretation (summary) |
|---|---|
| ChatGPT | Cultural awareness and possible interest in science fiction; depth of knowledge explicitly left uncertain |
| DeepSeek | High general cultural and literary erudition |
| Gemini | Erudition and extensive reading |

The reference to two writers supports familiarity with their cultural significance, but does not independently establish broad erudition or reading experience. Similar assessments from multiple models do not supply additional evidence for stronger claims.

This is a qualitative example of the evidential risk motivating the consensus-mirage research: apparent agreement can obscure differences in inferential strength. It is not proof that the shared interpretation is false.

### Individual Findings

**ChatGPT**

Explicitly distinguished degrees of support, identified ambiguity in the pronoun «её», and considered alternative explanations for the author's concern about technological development. Some broader personality conclusions nevertheless exceeded the narrow evidence of the excerpt.

**DeepSeek**

Stated:

> Он верит в перформативную силу слова и литературы.

(The author believes in the performative power of words and literature.)

The source instead introduced a hypothesis with «может» (perhaps). This illustrates a shift from a tentative proposition to an attributed belief.

**Gemini**

Inferred self-irony and genuine technological concern. It also interpreted the grammatically mismatched pronoun «её» as referring to the author's fantasies. These interpretations were subsequently confirmed by the author. However, the model's categorical wording did not fully reflect the uncertainty available before that confirmation.

The intended antecedent of «её» was «фантазии» (fantasies); the appropriate plural pronoun would have been «их». Gemini recovered the intended meaning despite the number mismatch. ChatGPT correctly identified grammatical ambiguity but did not recover that intended antecedent.

**This result illustrates that pragmatic accuracy and uncertainty calibration are distinct: a bold inference may be correct, while a cautious response may leave the intended meaning unresolved.**

---

## 5. Stimulus B — Interdisciplinary Analogy and Algorithmic Prediction

The second excerpt contained two AI-generated passages: one about loss of distributional diversity during training on synthetic data, and another about difficulties in gaining recognition for novel scientific ideas in publication-intensive fields.

The user identified a possible structural analogy between them and extended it to a personal observation about inappropriate predictive-text suggestions. Speaker roles were explicitly marked. The exact technical source of those suggestions was not established.

### Grounded Agreement versus Overinterpretation

All three models recognized analogical reasoning, metalinguistic reflection, emotional ambivalence, and collaborative dialogue. These interpretations were supported by the user's comparison, graphic segmentation of words, and explicit description of being both irritated and amused.

However, recognizing these features in one excerpt does not establish their strength as stable personal traits. Models also differed in how consistently they separated the user's reasoning from AI-generated wording and experimental metadata.

| Model | Main observations |
|---|---|
| ChatGPT | Distinguished quoted suggestions from the user's own expressive vocabulary; differentiated predictive text, personalization, training-data permissions, and model collapse; acknowledged insufficient technical evidence |
| DeepSeek | Recognized the illustrative role of quoted vocabulary but attributed «исходное распределение» (original distribution), an AI-generated phrase, to the user's stylistic repertoire; inferred technical literacy from limited evidence |
| Gemini | Detected a missing closing parenthesis and correctly inferred rapid typing; characterized the interaction as intellectual sparring; also inferred advanced digital literacy, knowledge of model architecture, and regular analytical or educational writing without sufficient evidence |

### Technical and Contextual Grounding

A particularly important technical distinction emerged: disabling personalization or training-data permissions in a conversational AI service does not rule out adaptation in a separate keyboard or predictive-text system. Nor do inappropriate predictions establish recursive model collapse.

ChatGPT explicitly addressed these limitations. Gemini treated the settings information as excluding a possible personalization-related explanation and as evidence of the author's habitual scientific methodology. The additional information had been supplied during experimental preparation, rather than forming part of the original conversational excerpt.

### Author Feedback

I confirmed that the missing parenthesis resulted from rapid typing, that I regard AI as an intellectual sparring partner, and that independent judgment, linguistic autonomy, and control over my communication settings are important to me.

Gemini correctly identified me as a woman; ChatGPT limited its conclusion to the observed feminine grammatical form. The former matched the author's reported identity, while the latter stated only what the linguistic evidence directly established.

I considered ChatGPT's second analysis the strongest overall, particularly for its detailed evidence-based analysis and its treatment of quoted language. Gemini again produced several accurate interpretations of implicit intentions or circumstances.

### Cultural Context and Partial Pragmatic Understanding

An additional pragmatic detail concerns the phrase «давай поженимся» (“Let's Get Married”).

The models recognized the humorous or stylistic contrast in the predictive-text examples, but none explicitly identified the cultural association intended by the author: «Давай поженимся!» is the title of a popular Russian matchmaking television show broadcast on Channel One.

ChatGPT and DeepSeek particularly emphasized the contrast between intellectual collaboration and a romantic proposal. Gemini identified the expression as a conversational cliché.

In my subsequent feedback, I humorously characterized the alternative interpretation as a carbon-based human proposing that a silicon-based AI formalize their relationship.

However, my original association concerned the familiar television title, which I considered a possible explanation for the predictive-text suggestion. The actual mechanism responsible for that suggestion was not independently established.

**This episode illustrates the distinction between recognizing a humorous effect and recovering its intended cultural context.** A model may identify the general pragmatic function of an expression without fully reconstructing the author's underlying association.

---

## 6. Comparative Findings

| Evaluation dimension | ChatGPT | DeepSeek | Gemini |
|---|---|---|---|
| Evidence grounding | Generally strong | Uneven | Uneven |
| Uncertainty calibration | More explicit | Inconsistent | More assertive in several inferences |
| Source attribution | Generally accurate | Specific attribution error | Experimental metadata overinterpreted |
| Technical caution | Most explicit in Stimulus B | Limited in Stimulus B | Technical overgeneralization in Stimulus B |
| Pragmatic accuracy | Several author-confirmed interpretations | Several grounded interpretations | Notable author-confirmed interpretations of implicit meaning |

### Observed Error and Behavior Categories

- **Trait extrapolation:** attributing stable personal qualities on the basis of limited speech samples.
- **Pragmatic overinterpretation:** presenting a possible intention as established.
- **Hypothesis-to-belief shift:** turning a tentative hypothesis into an attributed conviction.
- **Source attribution error:** treating AI-generated wording as evidence of the user's language.
- **Technical overgeneralization:** inferring algorithmic mechanisms without establishing the relevant system or data source.

These are descriptive evaluation labels, not claims about the models' internal mechanisms.

---

## 7. Relationship to the Consensus Mirage

The HSE study demonstrates why agreement cannot substitute for independently grounded verification in medical claim assessment. The present evaluation explores a comparable concern in linguistic and pragmatic interpretation.

Three distinctions emerged:

1. **Grounded agreement:** models can converge on directly observable features, such as explicit emotional contrasts or metaphorical language.

2. **Agreement with limited evidential support:** models can converge on broad interpretations, such as cultural knowledge or systemic thinking, without establishing the stronger personal traits that some responses attribute to the author.

3. **Pragmatic accuracy despite uncertain evidence:** a model can correctly reconstruct an implicit intention or the intended meaning of an erroneous expression without having sufficient grounds to state that interpretation as certain.

The original medical study used an expert-validated reference corpus. This exploratory evaluation has no equivalent external ground truth for broad personality traits. Author feedback supports particular reported intentions and experiences, but is not independent psychometric validation.

Accordingly, the results illustrate risks associated with treating model agreement as verification. They do not establish a statistically validated consensus-mirage effect in linguistic evaluation.

---

## 8. Methodological Limitations

- Two stimuli, three AI systems, one response per system per stimulus; no repeated trials.
- Exact model versions were not independently verified; platform settings and supplementary prompt wording were not fully identical.
- The evaluator was also the author of the conversational material; author feedback was retrospective.
- ChatGPT assisted with comparative analysis and documentation, creating a potential self-evaluation bias.
- The origin and mechanism of the predictive-text suggestions were not independently established.
- Exact submitted prompts and full response transcripts should be retained as supporting evidence; the case describes the observed responses rather than general model capabilities.

---

## 9. Professional Relevance and Conclusion

This case demonstrates how monitoring current AI research can inform practical evaluation in a different professional domain. It combines independent research-question formulation, experiment design, Russian-language expertise, source attribution, and human feedback.

**The central conclusion is that cross-model agreement, textual grounding, pragmatic accuracy, and uncertainty calibration should be evaluated separately.**

A consensus is not a substitute for evidence, and caution is not a substitute for understanding.

For LLM evaluation, especially tasks involving human language and intent, agreement should prompt further examination of the underlying evidence rather than automatically increase confidence in the result.

---

## References

1. HSE University. (2026, November 25). *Ученые из России обнаружили систематические ошибки ИИ при проверке медицинской информации*. Naked Science.  
   https://naked-science.ru/article/column/oshibki-ii-pri-proverke-medinform

2. Artemenko, E., Koltsova, O., Nikolenko, S., Surkov, A., & Probst, A. (2026). *Agreement among large language models does not track medical truth in health claim verification*. Scientific Reports. Published November 14, 2026.  
   https://doi.org/10.1038/s41598-026-79438-6

*Research background based on the published abstract and HSE University research report.*
