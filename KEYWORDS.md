**RAG (Retrieval-Augmented Generation)**<br>
**Simple:** The AI looks things up first, then writes its answer from what it found.
**Technical:** A retriever fetches relevant passages from an external corpus, and an LLM generator conditions on them to produce the answer.
**Evidence**
**Simple:** The retrieved pieces of information the AI uses to answer.
**Technical:** The retrieved units (passages, sentences, table cells, values) placed in the LLM's context.
Counterfactual
Simple: A "what if this were different?" version of the situation.
Technical: An altered copy of the input, used to see how the output changes under a controlled intervention.
Perturbation
Simple: Deliberately tweaking the input to see how the answer reacts.
Technical: A controlled modification of the input, here the retrieved evidence, used to measure the output's sensitivity.
Faithfulness
Simple: Does the answer actually follow the evidence it was given?
Technical: The degree to which the generated answer is grounded in the retrieved context. It is not the same as factual correctness, because a model can faithfully repeat a wrong document.
Explanation
Simple: The reason behind an answer: what influenced it.
Technical: An account of which input evidence causally drove the output. This project derives it from real input interventions, not from the model's own claims.

Perturbation operators (the four ways of changing evidence)

Ablation
Simple: Take a piece of evidence away and see if the answer changes.
Technical: Removing an evidence unit to measure its marginal contribution to the output.
Substitution
Simple: Swap a piece of evidence for a different one.
Technical: Replacing a unit with alternative content to test whether the model uses the context or ignores it.
Entity/Value Editing
Simple: Change a name, number or date (2024 → 2025, 94.5% → 81.2%).
Technical: Minimal edits to named entities or numeric/temporal values, to test fine-grained sensitivity to specific facts.
Negation/Contradiction Insertion
Simple: Flip a statement ("supports GPU" → "does not support GPU") or add one that clashes with existing evidence.
Technical: Inserting negated or conflicting statements to study how the model resolves inconsistent context.

Evidence importance

Necessary evidence
Simple: Remove it and the answer breaks.
Technical: A unit whose removal changes or invalidates the answer.
Sufficient evidence
Simple: On its own, it's enough to give the answer.
Technical: A unit (or set) that alone preserves the original answer when everything else is removed.
Minimal sufficient evidence set
Simple: The smallest group of evidence that still gives the same answer.
Technical: A subset that preserves the answer, where no proper subset does.
Minimal necessary evidence set
Simple: The smallest group of evidence whose removal changes the answer.
Technical: The smallest subset whose ablation flips or degrades the output.

Model knowledge and existing explanation methods

Parametric knowledge
Simple: What the model "already knows" from training.
Technical: Information encoded in the model's weights during pretraining.
Contextual knowledge
Simple: What the model was just handed in the prompt.
Technical: Information available only in the current input context, such as retrieved passages.
Parametric vs. contextual reliance
Simple: Is the model trusting its memory or the documents in front of it?
Technical: Measuring whether the output follows pretrained weights or the supplied context. If the evidence is edited and the answer doesn't move, parametric reliance is likely.
Attention-based explanation
Simple: Highlights the words the model "looked at" most.
Technical: Using attention weights as importance scores. High attention doesn't prove causal influence.
LLM self-explanation
Simple: Asking the model "why did you say that?"
Technical: A model-generated rationale. It can sound plausible without reflecting the model's actual computation.
Citation-based attribution
Simple: Pointing to the source the answer supposedly came from.
Technical: Linking generated claims to passages. A cited passage may be relevant without having influenced the answer.

Search and optimization

Exhaustive ablation
Simple: Try every possible combination of removals.
Technical: Evaluating all 2ⁿ subsets of n evidence units, which is computationally infeasible as n grows (2²⁰ ≈ 1 million).
Greedy search
Simple: At each step, pick whatever looks best right now.
Technical: Iteratively selecting the unit with the largest immediate effect. It is fast but can miss globally optimal sets.
Beam search
Simple: Keep several good options alive instead of just one.
Technical: Maintaining the top-k candidate subsets at each step, a middle ground between greedy and exhaustive.
Shapley-style sampling
Simple: Estimate each piece's fair share of credit by trying random combinations.
Technical: Monte Carlo approximation of Shapley values from cooperative game theory, averaging a unit's marginal contribution across sampled subsets.
Learned surrogate model
Simple: A cheap stand-in model that guesses which edits matter, so you don't call the big LLM every time.
Technical: A lightweight model trained to approximate the LLM's response to perturbations. It prioritizes candidates, which are then verified with real LLM calls.

Evaluation metrics

Answer-flip rate (AFR)
Simple: How often the answer changes after an edit.
Technical: AFR = (number of answer changes) / (total perturbation tests). It measures sensitivity, not faithfulness by itself.
Comprehensiveness
Simple: How much the answer suffers when the important evidence is removed.
Technical: The drop in output quality or probability after ablating the selected evidence. A larger drop means a more important selection.
Sufficiency
Simple: Can the selected evidence alone recreate the answer?
Technical: How well the original answer is preserved when only the selected evidence is kept.
Counterfactual consistency
Simple: If the evidence is changed, does the answer change to match?
Technical: The fraction of tests where the new output agrees with the edited evidence (e.g., 94.5% → 81.2% leads to an answer of 81.2%).
Human validation
Simple: Real people check whether the explanations make sense.
Technical: Human evaluation of explanations for correctness, clarity, evidence support and usefulness, complementing the automatic metrics.
