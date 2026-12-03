---
layout: post
title: "Re-presenting DreamCoder: from wake-sleep to amortized search"
date: 2026-12-02
tags: [AI, research]
---

This is an AI summarization of an AI-assisted paper reading session of a human (me). Towards the end, I outline distilled paper-reading methodology potentially reusable towards future prompts for AI assistance in paper reading.

---

I recently spent a surprisingly long time reading the DreamCoder paper. Not because its central idea was especially hard to understand, but because I kept finding that the paper's terminology did not line up cleanly with the operations it actually performed.

DreamCoder is usually introduced as a system for *wake-sleep Bayesian program learning*. It learns a domain-specific language (DSL), trains a neural recognition model, dreams up synthetic tasks, and alternates between waking and sleeping. Each of those descriptions is defensible. But taken together, they did not give me a satisfying picture of what the system was buying computationally, or why its different components belonged together.

I eventually tried a different exercise: instead of explaining the paper in the order in which it introduces its concepts, could I reconstruct the explanation from the computational problem upward?

The resulting presentation puts a different idea first:

> DreamCoder is a way to scale program search by amortizing computation across tasks. It turns the work spent solving previous problems into two reusable assets: a better search heuristic and a better vocabulary in which to express solutions.

This post documents that reconstruction as a case study. It is not a claim that the authors misunderstood their own work, nor a proposal for a finished universal method of reading papers. The point is narrower: show how following equations and implementation details can lead to a more useful explanatory hierarchy than simply inheriting a paper's framing.

## 1. Start with the computational bottleneck

DreamCoder solves problems by synthesizing programs. A task might be specified by a handful of input-output examples, and the system has to find a program that agrees with them.

For example, it might be shown:

- **[1, 2, 3]** maps to **[2, 4, 6]**;
- **[4, 3]** maps to **[8, 6]**;

and be asked to infer the function.

The search space is combinatorial. Even if the language is small and strongly typed, there can be an enormous number of well-typed programs. Most are irrelevant. A conventional synthesizer can enumerate candidates and execute them against the examples, but this is expensive.

There are two obvious ways to make this search cheaper.

1. **Make good solutions shorter.** If a solution can be expressed in five meaningful operations rather than thirty primitive operations, the search does not have to descend as far into the program tree.
2. **Make search prefer promising choices.** If the synthesizer can predict which operation is likely to be useful in a particular problem, it need not explore every syntactically possible continuation with equal enthusiasm.

These are different improvements. The first changes the representation of the search space. The second changes how the search explores it.

A fixed DSL can help with the first problem, but only if somebody has already designed the right abstractions. A hand-written search heuristic can help with the second, but only if somebody has already anticipated the domain's useful patterns.

DreamCoder's ambition is to learn both.

That is the starting point I found most illuminating: **the system is trying to improve not just its answers, but the machinery with which it finds future answers.**

## 2. The two things it learns

It helps to give the two learned assets names before introducing the paper's terminology.

### 2.1 A vocabulary that makes solutions shorter

The first asset is a growing library of reusable program fragments.

Suppose a system repeatedly discovers programs that traverse a list and apply some operation to every element. Initially, those programs may be expressed using low-level recursion, conditionals, and list constructors. If the system can recognize the common higher-level pattern, it can introduce a new library function corresponding to **map**.

After that, a future solution can invoke **map** directly instead of reconstructing the recursive machinery every time.

This is more than ordinary caching. The system is not merely remembering that a particular input had a particular output. It is changing the language in which future solutions are expressed.

The new primitive can itself be composed with earlier primitives, and later abstractions can be built on top of it. The library therefore becomes hierarchical: concepts learned later can refer to concepts learned earlier.

In the paper's terms, this is **library learning** or **abstraction learning**. The library is the system's learned DSL.

### 2.2 A near-oracle for search

The second asset is a neural network that learns which program-building decisions are promising for a given task.

I will call it a *near-oracle* for convenience. This is not an oracle that knows which program is correct. It is a learned heuristic that tries to put good candidates near the front of the search queue.

The distinction matters. The neural network does not replace symbolic search, and it does not certify solutions. The system still constructs candidate programs and checks them against the task. The network makes the search more selective.

For example, given input-output examples that suggest a list transformation, the network might assign higher probability to using **map** than to using an unrelated arithmetic or list operation. The enumerator then explores programs in an order influenced by those preferences.

This is **procedural learning**: learning how to use the available vocabulary efficiently.

The two assets are complementary:

- the library improves what can be expressed compactly;
- the neural model improves how efficiently the system searches for an expression.

Already, the paper looks less like a story about a particular neural architecture or a particular sleep algorithm, and more like a story about amortizing search.

## 3. What actually happens during a cycle?

With those two assets in view, the algorithm becomes easier to follow. Each iteration has three operations.

### 3.1 Wake: search for programs that solve real tasks

The system receives a batch of observed training tasks. For each task, it searches for a program in the current library.

The programs are represented as typed lambda-calculus expressions. The current library provides the available primitives, while the current weights define a prior over programs. The neural recognition model supplies task-conditioned preferences over program construction.

Candidate programs are enumerated and executed. For a deterministic input-output task, the likelihood is essentially a correctness test: a program gets positive likelihood if it produces the observed outputs for the observed inputs, and zero otherwise. In more general probabilistic tasks, the likelihood can score observations probabilistically.

The system retains a small beam of promising solutions for each task; the paper uses a maximum beam size of five.

This is important for the later learning stages. The system does not just record whether it solved a task. It retains actual programs that can be analyzed, refactored, and used as training targets.

The neural network is not doing symbolic verification. The implementation can enumerate programs under both the library prior and the task-conditioned recognition distribution; the latter is the learned guidance that makes the search task-sensitive. In either case, candidates are still checked by the symbolic evaluator.

### 3.2 Sleep: abstraction — improve the vocabulary

The first sleep operation changes the library.

The system takes programs discovered during waking and looks for ways to rewrite them into equivalent forms that expose reusable structure. It then proposes new library routines that could make those programs shorter.

This is not simply searching for identical subtrees. Two programs can implement the same higher-level pattern while having quite different surface syntax. DreamCoder therefore searches through bounded lambda-calculus refactorings: transformations that preserve program behavior while changing how the computation is expressed.

The paper's illustrative abstraction example starts from a very small functional basis (this illustrates the refactoring mechanism; it is not a claim that every benchmark starts from exactly that basis). The system discovers programs that double every element of a list and programs that subtract one from every element. Their original recursive implementations look different. After refactoring, both can be expressed using the same higher-order traversal pattern. That common pattern can be extracted as **map**.

The new primitive is added only if doing so improves the library's objective: the cost of describing the library itself must be outweighed by the savings in the descriptions of the programs that use it.

This is a compression objective, but with an important twist. It tries to expose *semantic* regularities, not merely repeated syntax.

The search over refactorings is itself enormous. The paper describes an example with roughly 10^14 possible refactorings, represented using a version-space data structure with roughly 10^6 nodes. The version space compactly represents many possible equivalent programs without explicitly enumerating every one. In the reported implementation, the number of lambda-calculus evaluation steps separating a program from its refactorings is bounded; the paper uses a bound of three.

This whole abstraction operation is symbolic. There is no neural network proposing the refactorings or deciding which lambda-calculus transformation to apply. The library is expanded by a symbolic search procedure guided by the library-scoring objective.

### 3.3 Sleep: dreaming — improve the search heuristic

The second sleep operation trains the recognition network.

There are two sources of training pairs:

- **Replay:** use real tasks encountered during waking, paired with programs found to solve them.
- **Fantasy:** generate synthetic tasks from the current program library, then train the network to predict programs that solve those tasks.

This is where the word *dreaming* can be misleading if one imagines a conventional neural generative model.

The generator is not a neural network. The library and its weights define a probabilistic prior over programs. The system generates candidate programs from that prior and executes them to obtain task observations.

For the input-output domains, the supplementary material makes an especially consequential implementation detail explicit: the inputs used for these dreamed tasks are drawn from the inputs appearing in the real training tasks.

The procedure is therefore roughly:

1. Collect the input values that occur in the observed training tasks.
2. Enumerate candidate programs from the current library prior, in order of prior probability.
3. Execute each candidate on those inputs, producing a synthetic set of input-output pairs.
4. Treat that behavior as a dreamed task.
5. If multiple programs produce the same behavior, retain a highest-prior, canonical program for that task.
6. Randomly select a subset of the resulting examples to form a training instance.
7. Train the recognition network on the task-program pair.

The dreams are not arbitrary tasks sampled from an unconstrained universe. Their input domain is anchored to the observed training inputs. This is a deliberate restriction, not an incidental implementation detail.

There is another important difference from the classic wake-sleep picture. In a conventional version, one might sample a latent program, execute it to get an observation, and train the recognition model to recover that exact sampled program. DreamCoder instead trains toward a canonical maximum-a-posteriori solution for the generated task. The program that originally generated the observations need not be the program used as the recognition target.

The paper reports a 50/50 mixture of replay and fantasy training. Replay keeps the network tied to the actual tasks it must solve; fantasies provide many more examples than the relatively small observed task corpus can supply.

So the dreaming phase does train a neural model, but it does not train a neural generator. It uses a symbolic program prior and an interpreter to manufacture supervised training data for the recognizer.

## 4. Why the wake-sleep framing felt awkward

The wake-sleep analogy is not entirely arbitrary. There is a generative model over programs, a recognition model that tries to infer programs from observations, and synthetic observations are used to train the recognition model.

But the analogy obscures the actual division of labor.

In the classical picture, the generative model and recognition model are trained in alternating phases. In DreamCoder, there are three distinct operations:

| Operation | What changes? | How? |
|---|---|---|
| Wake | The set of candidate solutions | Symbolic program search |
| Abstraction sleep | The library and its program prior | Symbolic refactoring and library induction |
| Dreaming sleep | The recognition network | Neural training on replay and fantasy pairs |

The generative model is the library plus its weights. The abstraction phase changes the library structure through symbolic refactoring and re-estimates the weights governing its program prior; it does not train a neural generator during wake. The dreaming phase uses that generative model to create tasks, but the model being trained in that phase is the recognition network.

The authors themselves acknowledge that their dreaming procedure differs from the original wake-sleep algorithm. That is fair. My point is not that the analogy is false, but that it is a poor place to begin if the goal is to understand what computation is being amortized.

The three operations are much easier to understand when introduced by their effects: find solutions, improve the vocabulary, improve the search heuristic.

## 5. The Bayesian objective: useful machinery, not the headline

The paper also gives a Bayesian formulation. This initially seemed like it ought to be central, because the paper repeatedly describes the system as performing Bayesian program learning.

The supplementary material defines a library as L = (D, θ):

- D is a set of lambda-calculus expressions: the discrete library structure;
- θ is a real-valued vector of weights that parameterizes the prior over programs generated from that library.

The joint score for a library and the observed tasks is:

~~~text
J(D, θ) = P(D, θ) × ∏_{x ∈ X} Σ_ρ P(x | ρ) P(ρ | D, θ)
~~~

The terms have fairly concrete meanings:

- P(D, θ) is a prior over candidate libraries and their weights. It favors simpler library definitions and places a prior over the weights.
- P(ρ | D, θ) is the probability assigned to a program by the current library.
- P(x | ρ) scores whether, or how well, that program explains task x.
- The sum over ρ marginalizes over possible programs that explain each task.

The formal objective selects a library structure D after integrating over θ, and then chooses a maximum-a-posteriori value of θ for that structure. In practice, the sum over all programs is intractable, so the system approximates it using a small beam of candidate programs per task.

This answers a question that can otherwise sound strange: are the primitives and their weights literally random? Not in the sense that the running system is constantly sampling a new language at random. The Bayesian formulation treats candidate library structures and weight vectors as hypotheses with prior probabilities; the algorithm searches for high-scoring values.

The prior over library structure is also closely related to a complexity penalty. In the supplement, the probability of a library decreases exponentially with the total size of its lambda-calculus expressions:

~~~text
P(D) ∝ exp(-λ × Σ_{d ∈ D} size(d))
~~~

The weight vector has a symmetric Dirichlet prior. The authors motivate the probabilistic framing as a way to handle uncertainty, noise, and continuous parameters.

I do not think this means the Bayesian formulation is meaningless or purely decorative. It gives the system a common objective for trading off library complexity against how well the library explains the discovered programs. It also provides a probabilistic interpretation for the program prior and the search heuristic.

But I did not find that the Bayesian framing needed to carry the conceptual weight of the whole explanation. In particular, the decision to marginalize over the weights rather than simply optimize them for each candidate library is a substantive Bayesian choice, but it is not what makes the overall computational strategy distinctive.

For the re-presentation, I would introduce the Bayesian machinery only after explaining the two kinds of amortization. It then answers a narrower question: how does the implementation score candidate libraries and program priors?

## 6. The neural network is a search policy, not a miniature programmer

Because DreamCoder predates the current LLM era, it is worth being precise about what its neural component actually does.

For sequential domains such as list processing and text editing, the paper uses a bidirectional GRU with 64 hidden units. It reads input-output examples using 64-dimensional symbol embeddings; the final hidden activations are max-pooled. For visual domains, it uses a convolutional network instead. The resulting representation is passed through an MLP with 128 hidden units and a ReLU activation.

The output is not a natural-language explanation or a complete program written token by token. In the main bigram parameterization, the network predicts a tensor of local conditional preferences. Informally, it estimates which library primitive is promising at a particular point in a syntax tree, given the parent primitive and which argument is being filled.

That is a domain-specific way to make a neural network useful to a symbolic enumerator. The enumerator still handles the typed syntax, constructs candidate programs, and executes them.

The bigram parameterization is an implementation choice, not the general idea. The supplement even notes that a domain with a very large primitive inventory used a unigram variant because the number of bigram parameters would otherwise grow quadratically. Another search procedure could consume a different form of learned guidance. The abstraction we want to preserve is simply:

> A neural model learns task-conditioned preferences that help a symbolic search procedure prioritize candidate constructions.

This distinction is useful because otherwise one can mistakenly think the paper's contribution depends on bigram grammars, or that the network itself is doing the program synthesis.

## 7. The two forms of amortization reinforce each other

We can now return to the computational motivation.

The paper offers a useful intuition for the difficulty of program search. Roughly speaking, search cost grows with both:

- **depth:** how many construction decisions a solution requires;
- **breadth:** how many plausible choices the search must consider at each decision.

The two learning mechanisms attack different dimensions.

Library learning reduces depth. A high-level abstraction replaces a long sequence of low-level operations with a shorter expression. This can make previously unreachable programs practically searchable.

Recognition learning reduces effective breadth. It assigns low probability to unpromising choices, so the enumerator spends less time exploring them.

There is a subtle interaction here. Adding a new primitive can actually increase the number of available choices at each program-construction step. A larger vocabulary is not automatically easier to search. But if the new primitive makes solutions much shorter, and the recognition model learns when to use it, the net effect can be favorable.

The two mechanisms also create a feedback loop:

1. A better recognition model finds more useful solutions during waking.
2. Those solutions give abstraction learning more material from which to discover reusable routines.
3. A richer library makes programs shorter and creates a more informative prior over candidate programs.
4. The richer prior produces more useful fantasies for training the recognition model.
5. The improved recognition model guides the next round of search more effectively.

This is the point at which I found the paper's pieces click together. Library learning and neural recognition are not two unrelated features bundled into one architecture. They are two ways of converting past search effort into future search efficiency.

The supplementary material makes the amortization interpretation explicit: training the recognition model amortizes the cost of finding programs with high posterior probability. Library learning supplies a second, representational form of amortization by making useful programs cheaper to express.

## 8. What does the paper actually establish?

The reconstruction is useful only if it remains tethered to what the system demonstrates.

DreamCoder was evaluated across several program-induction domains, including list processing, text editing, graphics, tower building, regular-expression induction, symbolic regression, and learning languages for physical laws and recursive functions. The training corpora were generally modest; the paper describes typical task counts on the order of 100–200.

The ablations are important here. The authors compare the full system with variants lacking library learning or recognition-model training. They report that both components contribute to performance. In text editing, for example, the system goes from solving 3.7% of held-out tasks before learning to 79.6% after learning under the reported ten-minute search budget.

That is meaningful evidence for the usefulness of the combined approach in these domains. It is not proof that amortized search always beats brute-force search, that the learned abstractions will transfer to arbitrary domains, or that the same architecture would scale to modern language-model tasks.

Nor does the paper establish that every kind of previous computation can be profitably converted into reusable search guidance. The success depends on having a program representation, an execution-based correctness test, a tractable enough abstraction space, and a useful distribution of related tasks.

Those limitations matter. The point of the reconstruction is to expose a potentially general strategy, not to pretend that DreamCoder has already solved the general problem.

## 9. How I would now introduce the paper

If I were presenting DreamCoder from scratch, I would use a different order from the paper's conceptual framing.

1. **The scaling problem:** program synthesis is combinatorial, and a fixed DSL leaves the system repeatedly searching the same large space.
2. **The central idea:** use computation spent on earlier tasks to improve future search.
3. **The two reusable assets:** a learned vocabulary that shortens programs, and a learned near-oracle that prioritizes search.
4. **The operational cycle:** solve observed tasks, symbolically abstract their solutions, and train the recognizer on replayed and dreamed tasks.
5. **The implementation:** typed lambda-calculus programs, a probabilistic library prior, refactoring through bounded equivalences, a neural recognition network, and an enumerative search procedure.
6. **The evidence and limitations:** ablations, benchmarks, and the conditions under which this form of amortization is likely to work.

Notice what has moved. Wake-sleep is no longer the opening concept. Bayesian inference is no longer the organizing principle. Bigram grammars are no longer mistaken for the general contribution. Each appears when it becomes necessary to explain a concrete operation.

This is not a matter of deleting technical details. In fact, the alternative presentation needs some of the details that a high-level summary might omit: the bounded refactoring search, the actual source of dream inputs, the role of the interpreter, and the way the recognition model's local predictions guide enumeration. Those details are what make the abstraction credible.

## 10. Principle-first methodological reconstruction

I would give the approach a name: **principle-first methodological reconstruction**.

The name is deliberately a little grander than the status of the method. This is one case study, not a validated recipe. But the exercise did produce a fairly concrete sequence of operations, and it is worth spelling them out rather than leaving the lesson at the level of "read the implementation carefully."

The key is to derive the explanation in stages. Each stage should resolve a question raised by the previous one.

### The derivation

**1. Start with the scaling problem.**

Do not begin with the paper's chosen labels—wake-sleep, Bayesian program learning, or neural-guided synthesis. First ask what computational bottleneck the system is trying to overcome.

In DreamCoder, the bottleneck is repeated combinatorial search. Given a task, a synthesizer enumerates programs in a fixed language and tests them. Even with types pruning invalid expressions, the number of candidates can grow rapidly with program size. When many related tasks arrive, the system repeatedly explores similar regions of the same representational space.

The problem is therefore not merely that an individual search is expensive. It is that the system has no systematic way to turn the computation spent on one task into a cheaper search for the next.

**2. Identify the general solution: amortize problem-solving computation.**

The natural response is to treat some of the work done on previous tasks as an investment in future tasks.

But what exactly can be retained? Remembering the answer to a solved task is ordinary caching, and only helps when the same task recurs. A more ambitious system should retain something that changes how it solves *different but related* tasks.

DreamCoder does this in two ways. It learns a better task-conditioned search policy, and it learns a better language in which to express candidate solutions. The first changes how the system searches; the second changes what it searches over.

This is the principle that organizes the rest of the architecture: **convert past search effort into reusable improvements to future search.**

**3. First mechanism: procedural learning.**

The first reusable asset is a neural recognition model—a learned near-oracle for deciding which program constructions deserve attention.

During waking, the system finds programs that solve observed tasks. Those task-program pairs become replay examples. During dreaming, it generates additional synthetic tasks from programs sampled or enumerated under the current library prior, executes those programs, and trains the recognizer to predict canonical high-prior solutions for the resulting behaviors.

The important point is not simply that a neural network is present. It is that the network is trained to imitate useful search outcomes, including outcomes manufactured by the system itself, so that future searches can reach promising candidates sooner.

This is procedural learning: the system learns *how to search* from the results of previous searches. It remains a heuristic, not a correctness oracle; candidate programs still have to be constructed and checked symbolically.

**4. Second mechanism: representational learning.**

A search policy can prioritize candidates, but it cannot make a solution short if the language has no concise way to express it.

DreamCoder therefore also learns abstractions. It examines programs found during waking, searches for behavior-preserving refactorings, and looks for common higher-level structure that can be extracted as a new library primitive.

The point is not just to save repeated text or cache a previously seen subtree. Two programs with different low-level implementations may be refactored into forms that reveal the same reusable operation. Once that operation becomes a library function, future programs can invoke it directly.

This is representational learning: the system learns *what vocabulary to think in*. It reduces the complexity of expressing solutions, and therefore can reduce the depth of the search needed to find them.

**5. Explain the interaction, not just the components.**

The two mechanisms are useful together because they feed one another.

- Better procedural guidance makes waking search more productive, yielding more solutions from which abstractions can be discovered.
- Better abstractions make useful solutions shorter and change the prior over programs.
- The updated library provides new material for synthetic task generation.
- The recognition model learns how to use the expanded vocabulary, improving the next round of search.

This feedback loop is the reason to put the two learning mechanisms in one system. Without it, they could look like separate add-ons: a neural heuristic beside a grammar-learning algorithm. With it, they become complementary forms of amortization—one procedural, one representational.

**6. Only now introduce the concrete implementation.**

Once the principle and the jobs of its components are clear, the technical details have somewhere to attach:

- **Program synthesis** supplies the task-solving problem: infer programs from input-output examples or other observations.
- **Typed enumeration** supplies the symbolic search procedure and prunes expressions that cannot be well-typed.
- **A probabilistic program grammar** supplies a prior over candidate programs in the current library.
- **The recognition model** supplies task-conditioned guidance for enumeration; in the main parameterization, local bigram preferences help score primitive choices in a syntax tree.
- **Symbolic refactoring** searches for behaviorally equivalent ways to express discovered programs and exposes reusable abstractions.
- **Synthetic task generation** executes programs drawn from the current library prior to create additional supervision for the recognition model.

This order matters. Bigram recognition is not the principle; it is one implementation of procedural guidance. A version-space representation for refactorings is not the principle; it is one implementation of abstraction discovery. Wake-sleep is not the explanation for why all the parts belong together; it is the paper's organizing analogy for a cycle whose computational roles can be described more directly.

### The six operations of the method

The derivation above can be turned into a practical workflow for reconstructing other papers. I would describe it as six operations:

| Operation | Question to answer | DreamCoder case study |
|---|---|---|
| **1. Mathematical decomposition** | What are the actual mathematical objects, distributions, objectives, and optimization problems? | Identify the library structure \(D\), its weights \(\theta\), the induced program prior, task likelihoods, and the objective that trades off library complexity against explaining the task set. |
| **2. Operational verification** | What does the implementation actually compute, store, update, sample, or execute? | Trace waking enumeration, beam retention, replay construction, fantasy generation, interpreter execution, refactoring search, and recognition-model training. |
| **3. Analogy auditing** | Which parts of the paper's conceptual analogies correspond to actual operations, and where do they stop fitting? | Separate the broad wake-sleep intuition from the specific procedure: dreaming uses a symbolic program prior and interpreter to create recognizer-training data; it is not simply a neural generator learning to reconstruct the exact latent program that generated each sample. |
| **4. Abstraction** | Which functions are essential to the method, and which mechanisms are domain-specific implementation choices? | Preserve "learn a task-conditioned search heuristic" while treating the bidirectional GRU, bigram parameterization, and particular neural heads as implementation choices. Preserve "discover reusable program abstractions" while treating bounded lambda-calculus refactoring and its version-space machinery as one implementation. |
| **5. Principle extraction** | What common objective explains why these components coexist? | Recognize the unifying objective as amortizing search: convert previous problem-solving into both more effective search guidance and a more expressive, compact representation. |
| **6. Deductive reconstruction** | Given that principle, in what order should the explanation introduce the problem, mechanisms, interactions, implementation, and evidence? | Present the repeated-search bottleneck first, then procedural and representational learning, their feedback loop, the concrete DreamCoder machinery, and finally the empirical results and limitations. |

These operations are related, but they are not interchangeable. Mathematical decomposition tells us what the formal objects mean; operational verification tells us whether the implementation actually manipulates them in the way we think. Analogy auditing checks whether the familiar conceptual language is faithful to those operations. Abstraction separates a component's role from its particular implementation. Principle extraction finds the reason the components belong together. Deductive reconstruction turns that reason into an exposition.

### The empirical question is the final check

A coherent reconstruction is not yet evidence that the underlying principle is useful. The empirical question is whether the accumulated investment actually pays for itself.

For DreamCoder, the strong version of that question is:

> After spending compute on learning a recognition model and expanding the library, does the system solve more held-out tasks—or solve them faster—than a conventional synthesizer given the same total compute budget?

That is a stricter question than whether the full system beats an ablation under one fixed search-time limit. A fair accounting should include the compute spent on waking, abstraction discovery, dream generation, and neural training, not just the cost of the final test-time search. It should also compare against a baseline that is allowed to spend the corresponding budget on ordinary search rather than on learning reusable machinery.

The paper's ablations provide evidence that both library learning and recognition training contribute to performance in its benchmark settings. For example, it reports a large improvement on held-out text-editing tasks after learning. But the broader compute-accounting question is the right empirical test of the amortization principle, and should not be silently treated as already settled by those ablations.

This distinction is important to the method itself. Principle-first reconstruction should make a paper's central empirical wager *more visible*, not turn an attractive interpretation into an established result.

The general discipline, then, is to move repeatedly between three levels:

1. **Formal:** what objective and mathematical objects are specified?
2. **Operational:** what does the algorithm actually do?
3. **Conceptual:** what general computational strategy do those operations instantiate?

The reconstruction is strongest when each conceptual claim can be traced back down to formal and operational evidence—and when the empirical claim is kept separate from the explanatory elegance of the story.

---

## References

- Kevin Ellis et al., [“DreamCoder: Growing generalizable, interpretable knowledge with wake-sleep Bayesian program learning”](https://arxiv.org/abs/2006.08381), 2020.
- [DreamCoder paper and supplementary material](https://www.cs.cornell.edu/~ellisk/documents/dreamcoder_with_supplement), especially §§S4.1, S4.5, S4.6, and S4.7.
- Kevin Ellis et al., [“DreamCoder: growing generalizable, interpretable knowledge with wake–sleep Bayesian program learning”](https://doi.org/10.1098/rsta.2022.0050), *Philosophical Transactions of the Royal Society A*, 2023.
