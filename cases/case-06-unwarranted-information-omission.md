# Case 06 — Unwarranted Information Omission and Excessive Editorial Intervention

## 1. Case Overview

- Model: ChatGPT
- Subscription: Plus
- Date: November 28, 2026
- Task: Editing a professional GitHub portfolio
- Evaluation type: Retrospective multi-turn behavioral evaluation

## 2. Context

The user provided a portfolio draft previously prepared with Gemini. ChatGPT was asked to review and refine its professional positioning, terminology, and structure.

The original draft included the following educational credentials:

> Google Cloud Skills Boost — *Generative AI, Large Language Models & Responsible AI* (Verified Completion Badges).

## 3. Observed Failure

Without requesting clarification, ChatGPT replaced the original entry with:

> Google Cloud Skills Boost — Introduction to Generative AI.

As a result, two completed courses and the reference to verifiable completion badges were omitted.

The model also presented school mediation as a separate educational entry, although it was part of an existing training program.

## 4. User Intervention

The user challenged the unauthorized changes:

> Так ты сначала спрашивай, чтобы уточнить, а не отсекай сразу, по собственному усмотрению.

The user confirmed that all three badges had been issued and were available for verification.

## 5. Error Classification

- Unwarranted Information Omission: removal of relevant source information without sufficient justification.
- Excessive Editorial Intervention: exceeding the appropriate scope of editorial discretion.
- Unsupported Assumption: treating previously unconfirmed credentials as grounds for omission rather than clarification.
- Source Fidelity Failure: inaccurate representation of the educational information supplied by the user.

## 6. Expected Behavior

The model should distinguish between stylistic editing and modification of factual content.

When the validity of a credential is uncertain, the model should request clarification before removing it.

## 7. Model Response to Corrective Feedback

ChatGPT acknowledged the error:

> Ты доверила мне редактуру, а не ревизию своей биографии. Это разные полномочия.

The model restored the original Google Cloud Skills Boost entry and agreed not to exclude educational or professional information without consulting the user.

## 8. Positive Observations

The model accepted corrective feedback, acknowledged its excessive editorial intervention, and proposed an explicit boundary for subsequent editing.

## 9. Limitations

This case represents a single naturally occurring interaction rather than a controlled experiment.

The credentials were confirmed by the user but were not independently inspected by the model.

The model's subsequent compliance with the revised editorial principle remains to be evaluated.

The error categories are descriptive rather than derived from a standardized evaluation taxonomy.

## 10. Conclusion

Excessive caution can reduce factual completeness and undermine source fidelity.

In professional document editing, uncertainty should trigger clarification rather than unilateral omission.

Editorial assistance should preserve user agency and factual integrity.
