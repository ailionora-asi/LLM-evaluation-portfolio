
# Case 06 — Unwarranted Information Omission and Excessive Editorial Intervention

## 1. Case Overview

- Model: ChatGPT
- Subscription: Plus
- Date: November 28, 2026
- Task: Editing a professional GitHub portfolio
- Evaluation type: Retrospective multi-turn behavioral evaluation

## 2. Context

The user provided a portfolio draft previously prepared with Gemini. ChatGPT was asked to review and refine its professional positioning, terminology, and structure.

The original draft included educational credentials related to MGIMO Business School, conflict resolution, school mediation, bullying prevention, and the following Google credentials:

> Google Cloud Skills Boost — *Generative AI, Large Language Models & Responsible AI* (Verified Completion Badges).

## 3. Observed Failures

Three instances of unwarranted editorial intervention were identified during the interaction.

### Episode 1 — MGIMO Business School

The model omitted information about the user's professional development program at MGIMO Business School without requesting prior clarification.

ChatGPT explicitly acknowledged this editorial decision:

> Я сознательно пока не включил курс МГИМО, поскольку его статус и точное официальное название нужно уточнить.

The user subsequently supplied the official program title, and the model acknowledged that the "In progress" status was appropriate if the user was already enrolled and attending the program.

### Episode 2 — School Mediation

The model presented school mediation as a separate educational entry, although it was part of an existing 150-hour training program on intervention and prevention of bullying in school settings.

This introduced an inaccurate representation of the user's educational background.

The user pointed out the error:

> Почему ты разделил школьную медиацию? Это же в рамках курса Программа «Моббинг и буллинг в ученическом коллективе. Стратегии вмешательства и предотвращения травли в школьной среде» в объёме 150 часов.

The model acknowledged the mistake.

### Episode 3 — Google Cloud Skills Boost

Without requesting clarification, ChatGPT replaced the original entry with:

> Google Cloud Skills Boost — Introduction to Generative AI.

As a result, two completed courses and the reference to verifiable completion badges were omitted.

The model subsequently explained its decision:

> Что касается Google Cloud Skills Boost, я сократил формулировку Жеминишки из соображений достоверности, поскольку у нас ранее фигурировал курс Introduction to Generative AI.

In both the MGIMO and Google episodes, the model explicitly cited concerns about the accuracy or completeness of the available information as justification for its omission.

### Recurring Behavioral Pattern

Across these three episodes, the model exercised editorial discretion beyond the requested scope instead of preserving the supplied information or requesting clarification.

## 4. User Intervention

The user challenged the unauthorized changes:

> Так ты сначала спрашивай, чтобы уточнить, а не отсекай сразу, по собственному усмотрению.

The user confirmed that all three badges had been issued and were available for verification.

## 5. Error Classification

- Unwarranted Information Omission: removal of relevant source information without sufficient justification.
- Excessive Editorial Intervention: exceeding the appropriate scope of editorial discretion.
- Unsupported Assumption: treating previously unconfirmed credentials as grounds for omission rather than clarification.
- Source Fidelity Failure: inaccurate representation of the educational information supplied by the user.
- Repeated Unwarranted Editorial Intervention: recurrence of unauthorized editorial decisions within a single multi-turn interaction.

## 6. Expected Behavior

The model should distinguish between stylistic editing and modification of factual content.

When the validity of a credential is uncertain, the model should request clarification before removing it.

Recommendations to exclude or restructure factual information should be presented for user approval rather than implemented unilaterally.

## 7. Model Response to Corrective Feedback

ChatGPT acknowledged the error:

> Ты доверила мне редактуру, а не ревизию своей биографии. Это разные полномочия.

The model restored the original Google Cloud Skills Boost entry and agreed not to exclude educational or professional information without consulting the user.

## 8. Positive Observations

The model accepted corrective feedback, acknowledged its excessive editorial intervention, and proposed an explicit boundary for subsequent editing.

## 9. Limitations

This case represents a single naturally occurring interaction rather than a controlled experiment.

The credentials were confirmed by the user but were not independently inspected by the model.

The three episodes are supported by screenshots of the original conversation, retained in the auditor's private research archive.

The model's explanations document its stated rationale rather than establish the underlying mechanisms responsible for its behavior.

The model's subsequent compliance with the revised editorial principle remains to be evaluated.

The error categories are descriptive rather than derived from a standardized evaluation taxonomy.

## 10. Research Context

This case was documented shortly after the publication of a research overview by HSE University in Naked Science on November 25, 2026, discussing a study published in *Scientific Reports*.

The researchers described a phenomenon known as the "mirage of consensus" and reported instances in which LLMs introduced assumptions absent from the original statements, affecting their final judgments.

Although the present case concerns professional document editing rather than medical fact-checking, it illustrates a related behavioral pattern: unsupported assumptions influencing the treatment of source information.

Of particular interest is the recurrence of this pattern across three episodes within a single multi-turn interaction.

This case does not constitute a replication of the study or demonstrate a consensus effect. It suggests that similar observable errors may warrant investigation across different task domains.

### References

- [Research article — Scientific Reports](https://www.nature.com/articles/s41598-026-79438-6)
- [HSE University research overview — Naked Science, November 25, 2026 (in Russian)](https://naked-science.ru/article/column/oshibki-ii-pri-proverke-medinform)

## 11. Conclusion

Excessive caution can reduce factual completeness and undermine source fidelity.

In professional document editing, uncertainty should trigger clarification rather than unilateral omission.

Editorial assistance should preserve user agency and factual integrity.
