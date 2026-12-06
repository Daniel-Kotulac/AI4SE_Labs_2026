# Assessment by human lecturer

# Week 03 Prompting
- Awarded: 2b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1b
- Commentary: 

## Task 2
- Awarded: 1b
- Commentary: nice comparison, a violin plot with inference times would have been nice; for some extra prompting techniques, look up CoT and few-shot

## Task 3
- Awarded: 0b
- Commentary: nothing submitted

## Task 4
- Awarded: 0b
- Commentary: nothing submitted

# Week 04 Requirements
- Awarded: 5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 5b
- Commentary: nice explanation of all agents and good catch that lead to fixing the consolidator prompt; cool extra features of the output document - priority reasoning (or so I understood the extra section), consistency review, requirement classification; source_tag is a great defense against hallucinations (i.e. bullshit - from 'ChatGPT is bullshit' paper); some other extra steps as bind_discarded_sources, merge_exact_duplicates are great ideas; use of parallelism is nice; MAX_EXPLANATION_WORDS is maybe a bit drastic, but certainly more cost-aware and faster then prompting LLM to simplify it
- Breakdown:

| SPEC | IS_MET | POINTS | COMMENTARY |
|---|---|---|---|
| ANS1. At least 3 agentic (LLM-invoking) nodes | Yes | 0.4 | |
| ANS2. At least 1 deterministic (non-AI) node | Yes | 0.4 | |
| ANS3. At least 1 feedback loop | Yes | 0.4 | |
| ANS4. At least 3 different LLM models | Yes | 0.4 | |
| ANS5. Implemented in Python's LangGraph framework | Yes | 0.4 | |
| OS1. Single structured document | Yes | 0.33 | |
| OS2. Unique identification of each requirement | Yes | 0.33 | |
| OS3. No (semantically) duplicate requirements | Yes | 0.33 | |
| OS4. Tracing - for each requirement, from which input documents was it derived? | Yes | 0.33 | |
| OS5. Each requirement should have a short descriptive name and a paragraph-long explanation | Yes | 0.33 | |
| OS6. Each requirement should have assigned its priority; priority scale should be explained in the document | Yes | 0.33 | |
| OS7. Consistency across requirements - consistent language and vocabulary, no semantically contradictive/conflicting requirements | Yes | 0.33 | |
| OS8. Completeness - Make sure not to ignore requirements from the input documents | Yes | 0.33 | |
| OS9. Blacklist - if an identified requirement is discarded because it is confiting, or nonsensical, it should also be recorded in separate section with explanation why it was discarded | Yes | 0.33 | |

# Week 05 Designing
- Awarded: 4.5b out of 5b
- Commentary: Breakdown below

## Task 1
- Awarded: 1.5b
- Commentary: nice exploration of different architectures across different views; key design points expected from any architecture is a nice touch

## Task 2
- Awarded: 1b
- Commentary: the ADR is nicely structured; I appreciate the re-iteration; it is missing one important part - rationale why the final option was selected; I appreciate the subtle detail of marking the architecture as 'proposed'

## Task 3
- Awarded: 2b
- Commentary: the skill looks great; nice that you supply extra materials such as ADR template; great that you explicitly try to bound the behavior ('without overstating certainty'); good that you observe quality and speed improvement with the skill - the skill can spare you of writing lengthy instructions in repeated tasks; the habit of storing completed (complex) tasks/sessions as skills and reusing them can help you create your own personal toolbox you can rely on