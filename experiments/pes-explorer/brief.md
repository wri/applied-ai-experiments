---
title: "PES Explorer: First Field Test"
type: prototype
status: done

targets: feature
themes:
  - evals
  - prototyping
tags:
  - restoration
  - rag
  - human-evaluation

demo:
  enabled: false
---

# PES Explorer: First Field Test

> A first experiment testing early interest for the PES Explorer prototype. This tool is a chatbot that answers questions about payments for ecosystem services (PES) and shows the sources behind its answers. In this first experiment, policymakers and NGO staff tried an early version of the prototype and rated its answers for clarity, coverage, and citations.

What is the PES Explorer?
* A RAG-based AI chatbot that answers questions about payments for ecosystem services (PES) and shows the sources behind its answers. 

This experiment was centered around an initial prototype presented at the Costa Rica PES Dialogue. This was an opportunity to directly engage policymakers and NGO staff, to introduce the prototype, and evaluate the level of interest. The team designed and colelcted structured feedback on the quality of the tool. 

**Experiment Author:** Jack Seevers

## Before

### What problem or question does this address?

Knowledge about payments for ecosystem services (PES) is scattered across government policies, reports, and publications from WRI and its partners. 

The project imaginges an AI tool built on a corpos of these documents that can provide high quality research and anslysis about PES. Would such a tool help policymakers, and the organizations that advise them, find the information they need? 

The first field test gives the Restoration Works team evidence to decide whether to invest in this way of delivering restoration knowledge.

### What does this experiment actually do?

PES Explorer adapts AskWRI’s retrieval setup to a collection of WRI publications, partner resources, and official government policies. The internal policy team reviews AI-generated document tags. The prototype shows cited passages, document previews, and the organizations behind the sources alongside its answers.

### What signals are we looking for?

This first round of experiments sought engagement and quality signals at the Costa Rica Dialogue, where attendees were strong representatives of expert users of the product. 

- **Attendance:** How many people chose to attend and learn about the tool? 
- **Engagement:** Do attendees try the prototype, ask follow-up questions, or point out sources they want added?
- **Answer quality:** How do users rate the clarity, coverage, and citations of answers to their own questions? What gaps do their comments surface?
- **Usefulness in practice:** Can users find information they can use in their policy work? The field test can surface examples and perceived usefulness; measuring improvement would require comparing how people perform the same tasks using their usual sources.

### What are the boundaries?

This round covers internal testing and one external field test at the Costa Rica dialogue in October 2026. The document collection was intentionally incomplete, and the team had yet to define formal inclusion criteria. The field test used questions attendees chose themselves, with no comparison against their usual research workflow.

---

## Learnings

- Build answer-level feedback into a prototype before putting it in front of users. A short rubric for clarity, coverage, and citations gives future iterations a baseline; optional comments help explain what the ratings alone can’t.
- Showing a prototype with an incomplete document collection can help fill it. At the Costa Rica dialogue, participants who spotted missing sources sometimes emailed the documents themselves.
- Test whether direct questions about a policy retrieve and cite the official text. In internal testing, indexing policies alongside research papers surfaced analyses instead of the policies themselves. Policy-specific instructions and metadata helped the prototype cite the original documents.

---

## After

**Outcome:** Confirmed early engagement at the Costa Rica dialogue and established a structured human-evaluation baseline for future iterations; improvement over users’ usual research workflow remains unmeasured.

PES Explorer can continue to iterate and improve, using further touchpoints with external users and stakeholders as milestones for next experiments. An upcoming event in Cameroon could build on the findings so far, and conduct continued or new experiments. 


### Signal check

- **Engagement — Confirmed in this setting.** Jack estimated that 15–20 of roughly 70 attendees asked at least one question. Several asked multiple questions, and some participants followed up by sending missing sources.
- **Usefulness in practice — Inconclusive.** Attendees expressed interest in having scattered PES knowledge in one place. The round did not measure whether they could find usable information more reliably or efficiently than with their usual sources.

**LLM evaluations: answer quality.** AI evaluations are structured assessments of an AI system’s behavior against a set of expectations and criteria. The Costa Rica round used structured human review: attendees assessed answers to their own questions directly in the prototype.

- **What reviewers assessed:** Clarity, coverage, and citations, with an optional written comment. This captured how participants judged individual answers and what they found missing.
- **What the evaluation established:** The ratings give the team a first-round answer-quality baseline. Written comments helped identify gaps, including specific missing documents that participants sent to the team. A future round can reuse the rubric and repeat a subset of questions to assess changes.
- **What remains open:** The ratings describe how participants judged answers to the questions they chose. Testing how consistently the prototype performs across priority policy questions would require a defined question set and clearer collection scope.

### What happened?

The team assembled the collection from WRI and partner materials, then ran an internal answer-quality review and refined the prototype before the dialogue. The Costa Rica session was its first external test. The team debriefed afterward and paused further work pending a decision about the next round.

**Relationship to AskWRI.** PES Explorer and AskWRI are independent efforts that both use retrieval-augmented generation (RAG): they retrieve passages from a document collection and use those passages to answer questions.

- **What PES Explorer reused:** AskWRI’s retrieval setup, several metadata fields, and elements of its evaluation rubric.
- **Where PES Explorer differs:** Its collection includes partner publications and official government policies alongside WRI material. Its interface puts cited passages, document previews, and contributing organizations alongside the answer.
- **Where they could converge:** If AskWRI develops reusable building blocks, future versions of PES Explorer could share components for document ingestion, metadata, retrieval, or evaluation while keeping their own collection and interface.

### What would you recommend?

Use the Costa Rica ratings and comments to prioritize changes. A possible follow-up at the Cameroon dialogue could use the same rubric, repeat a small set of comparable questions, and leave room for locally relevant ones. If the decision is whether PES Explorer improves policy research, compare it with participants’ usual workflow on a few realistic tasks.

### What decisions and tradeoffs came up along the way?

- The team tested with an incomplete collection rather than waiting for more submissions. That let users show which gaps mattered to them, but without clear inclusion criteria it was hard to distinguish missing sources from material outside the intended scope.
- Reusing AskWRI’s metadata fields kept open the option of transferring the collection later if the team decided to stop developing PES Explorer.
