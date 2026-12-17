# Glossary of Key Concepts

*Counterfactual Evidence Perturbation for Faithful Explanation of RAG Outputs*

Each term is given in two registers: a plain-language **Simple** meaning and a precise **Technical** definition.

## 1. Core Concepts

| TERM | SIMPLE DEFINITION | TECHNICAL DEFINITION |
|---|---|---|
| **RAG (Retrieval-Augmented Generation)** | The AI looks things up first, then writes its answer from what it found. | A retriever fetches relevant passages from an external corpus, and an LLM generator conditions on them to produce the answer. |
| **Evidence** | The retrieved pieces of information the AI uses to answer. | The retrieved units (passages, sentences, table cells, values) placed in the LLM's context. |
| **Counterfactual** | A "what if this were different?" version of the situation. | An altered copy of the input, used to see how the output changes under a controlled intervention. |
| **Perturbation** | Deliberately tweaking the input to see how the answer reacts. | A controlled modification of the input, here the retrieved evidence, used to measure the output's sensitivity. |
| **Faithfulness** | Does the answer actually follow the evidence it was given? | The degree to which the generated answer is grounded in the retrieved context. It is not the same as factual correctness, because a model can faithfully repeat a wrong document. |
| **Explanation** | The reason behind an answer: what influenced it. | An account of which input evidence causally drove the output. This project derives it from real input interventions, not from the model's own claims. |

## 2. Perturbation Operators

The four ways of changing evidence.

| OPERATOR | SIMPLE DEFINITION | TECHNICAL DEFINITION |
|---|---|---|
| **Ablation** | Take a piece of evidence away and see if the answer changes. | Removing an evidence unit to measure its marginal contribution to the output. |
| **Substitution** | Swap a piece of evidence for a different one. | Replacing a unit with alternative content to test whether the model uses the context or ignores it. |
| **Entity/Value Editing** | Change a name, number or date (2024 → 2025, 94.5% → 81.2%). | Minimal edits to named entities or numeric/temporal values, to test fine-grained sensitivity to specific facts. |
| **Negation/Contradiction Insertion** | Flip a statement ("supports GPU" → "does not support GPU") or add one that clashes with existing evidence. | Inserting negated or conflicting statements to study how the model resolves inconsistent context. |

## 3. Evidence Importance

| TERM | SIMPLE DEFINITION | TECHNICAL DEFINITION |
|---|---|---|
| **Necessary evidence** | Remove it and the answer breaks. | A unit whose removal changes or invalidates the answer. |
| **Sufficient evidence** | On its own, it's enough to give the answer. | A unit (or set) that alone preserves the original answer when everything else is removed. |
| **Minimal sufficient evidence set** | The smallest group of evidence that still gives the same answer. | A subset that preserves the answer, where no proper subset does. |
| **Minimal necessary evidence set** | The smallest group of evidence whose removal changes the answer. | The smallest subset whose ablation flips or degrades the output. |

## 4. Model Knowledge and Existing Explanation Methods

| TERM | SIMPLE DEFINITION | TECHNICAL DEFINITION |
|---|---|---|
| **Parametric knowledge** | What the model "already knows" from training. | Information encoded in the model's weights during pretraining. |
| **Contextual knowledge** | What the model was just handed in the prompt. | Information available only in the current input context, such as retrieved passages. |
| **Parametric vs. contextual reliance** | Is the model trusting its memory or the documents in front of it? | Measuring whether the output follows pretrained weights or the supplied context. If the evidence is edited and the answer doesn't move, parametric reliance is likely. |
| **Attention-based explanation** | Highlights the words the model "looked at" most. | Using attention weights as importance scores. High attention doesn't prove causal influence. |
| **LLM self-explanation** | Asking the model "why did you say that?" | A model-generated rationale. It can sound plausible without reflecting the model's actual computation. |
| **Citation-based attribution** | Pointing to the source the answer supposedly came from. | Linking generated claims to passages. A cited passage may be relevant without having influenced the answer. |

## 5. Search and Optimization

| METHOD | SIMPLE DEFINITION | TECHNICAL DEFINITION |
|---|---|---|
| **Exhaustive ablation** | Try every possible combination of removals. | Evaluating all 2ⁿ subsets of n evidence units, which is computationally infeasible as n grows (2²⁰ ≈ 1 million). |
| **Greedy search** | At each step, pick whatever looks best right now. | Iteratively selecting the unit with the largest immediate effect. It is fast but can miss globally optimal sets. |
| **Beam search** | Keep several good options alive instead of just one. | Maintaining the top-k candidate subsets at each step, a middle ground between greedy and exhaustive. |
| **Shapley-style sampling** | Estimate each piece's fair share of credit by trying random combinations. | Monte Carlo approximation of Shapley values from cooperative game theory, averaging a unit's marginal contribution across sampled subsets. |
| **Learned surrogate model** | A cheap stand-in model that guesses which edits matter, so you don't call the big LLM every time. | A lightweight model trained to approximate the LLM's response to perturbations. It prioritizes candidates, which are then verified with real LLM calls. |

## 6. Evaluation Metrics

| METRIC | SIMPLE DEFINITION | TECHNICAL DEFINITION |
|---|---|---|
| **Answer-flip rate (AFR)** | How often the answer changes after an edit. | AFR = (number of answer changes) / (total perturbation tests). It measures sensitivity, not faithfulness by itself. |
| **Comprehensiveness** | How much the answer suffers when the important evidence is removed. | The drop in output quality or probability after ablating the selected evidence. A larger drop means a more important selection. |
| **Sufficiency** | Can the selected evidence alone recreate the answer? | How well the original answer is preserved when only the selected evidence is kept. |
| **Counterfactual consistency** | If the evidence is changed, does the answer change to match? | The fraction of tests where the new output agrees with the edited evidence (e.g., 94.5% → 81.2% leads to an answer of 81.2%). |
| **Human validation** | Real people check whether the explanations make sense. | Human evaluation of explanations for correctness, clarity, evidence support and usefulness, complementing the automatic metrics. |
