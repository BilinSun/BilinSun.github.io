---
layout: post
title: "Agent siphonophores: simplifying how we think about multi-agent systems"
date: 2026-12-07
tags: [AI, programming]
---

AI use disclosure: The central abstraction and motivating insights arose from my experience developing a project with two collaborating LLM instances. I contributed the central siphonophore analogy, and then asked ChatGPT to develop the insight into a blogpost, incorporate incidents from the development history, and research relevant academic literature. The prose is largely AI-written, with my review and revisions.

---

When we talk about multi-agent systems, we tend to count agents according to the number of LLM instances involved. A system involving one instance is a single-agent system; a system involving several is a multi-agent system.

This distinction is technically convenient, but I think it conflates two rather different situations. Separating them can considerably simplify how we reason about agentic systems, particularly when designing arrangements for software development.

## What constitutes one agent?

Imagine two software development arrangements.

In the first, I have several LLM instances working on different tasks in the same project. One implements a feature, another fixes a bug, and another improves the documentation. Each is responsible for carrying out its respective task end-to-end.

In the second, I have two LLM instances working together on a single task. One writes code and makes engineering decisions, while the other interacts with the target environment, runs experiments, and reports observations. Neither can carry the task to completion independently.

Both arrangements involve multiple LLM instances. Yet the challenges posed by the two arrangements are fundamentally different.

In the first arrangement, much of the difficulty comes from concurrency: avoiding conflicting changes, coordinating dependencies, and integrating the results of different contributors. These are familiar problems in collaborative software development, regardless of whether the contributors are humans or LLMs.

In the second arrangement, something more interesting is happening. We have distributed the functions that would ordinarily belong to a single agent across several collaborating LLM instances.

I would call the latter an **agent siphonophore**.

The name comes from siphonophores, colonial marine organisms composed of specialized individuals that function together as an integrated whole. The Portuguese man-of-war is a familiar example. Its constituent individuals perform different functions, but understanding the entire organism does not ordinarily require reasoning about each of them separately.

![A physonect siphonophore]({{ '/assets/2026-12-07-Agent-siphonophores/Physonect_siphonophore_Puerto_Rico_April_2015.png' | relative_url }})

*A siphonophore consists of specialized individuals functioning together as an integrated organism. Image courtesy of NOAA, public domain, via [Wikimedia Commons](https://commons.wikimedia.org/w/index.php?title=File:Physonect_siphonophore_Puerto_Rico_April_2015.png&oldid=1047358991).*

Similarly, an agent siphonophore consists of several collaborating LLM instances that collectively aspire to function as one effective agent.

Under this interpretation, an agent is a functional unit of agency rather than necessarily a single LLM instance, conversation, process, or execution environment.

## External behavioral equivalence

Once we adopt this abstraction, a useful design criterion emerges:

**An agent siphonophore should function identically, or at least comparably, to a single end-to-end agent from the perspective of someone interacting with it.**

This does not mean that its observable behavior must literally be identical. After all, one reason to construct a siphonophore is to obtain capabilities or performance that a single LLM instance might not provide.

Rather, we want to preserve the useful properties of an end-to-end agent: its ability to maintain context, exercise judgment, carry out a task, learn from mistakes, and continue working toward an objective without requiring someone else to manage every intermediate step.

The internal organization may be arbitrarily complicated. But ideally, that complexity should remain internal.

This gives us a way to reason about a multi-LLM arrangement without having to develop an entirely new theory of agentic behavior. We can first reason about the arrangement as if it were one agent, then examine whether its internal organization actually supports that abstraction.

When the abstraction fails, we have a reasonably precise question to ask: what property of an ordinary end-to-end agent has the arrangement failed to preserve?

### Some conceptual predecessors

This way of thinking has precedents considerably older than modern LLMs.

In [*The Society of Mind*](https://www.simonandschuster.com/books/Society-Of-Mind/Marvin-Minsky/9780671657130) (1986), Marvin Minsky describes intelligence as arising from the organization of smaller processes. Particularly relevant here is his distinction between the internal and external perspectives on a functional component: depending on our purpose, we can reason about a component as a whole or examine the smaller processes that constitute it.

An even closer predecessor is the notion of a *holonic multi-agent system*. In their 1999 report [*Holonic Multi-Agent Systems*](https://www.dfki.de/en/web/research/projects-and-publications/publication/6158), Christian Gerber, Jörg Siekmann, and Gero Vierke describe agents merging into a larger entity, called a holon, which:

> acts — when seen from the outside — just as a single agent again.

This is remarkably close to the external behavioral equivalence criterion proposed above.

In the context of contemporary AI, the Berkeley AI Research group's article [*The Shift from Models to Compound AI Systems*](https://bair.berkeley.edu/blog/2024/02/18/compound-ai-systems/) (2024) also argues for reasoning at the level of systems composed of interacting models, retrieval mechanisms, and tools rather than treating the individual model as the primary unit of analysis.

The agent siphonophore is therefore not a wholly new architectural idea. What interests me here is its application to modern LLM-based agents, particularly as a way to simplify reasoning about the organization, behavior, and shortcomings of such arrangements.

## An example from software development

I encountered this problem while developing [StageGuard](https://github.com/BilinSun02/StageGuard), an experimental macOS utility.

The development arrangement involved two LLM instances with substantially different capabilities. One had efficient programmatic access to the project's repository and was responsible for most of the coding, engineering decisions, and coordination. The other could interact with a macOS virtual machine through a computer-use interface, build the software, perform native experiments, and collect runtime evidence.

The arrangement made sense because of the asymmetry in capabilities. The coding instance could efficiently inspect and modify source code but could not directly observe native macOS behavior. The testing instance could observe that behavior, but performing ordinary repository work through graphical interaction was comparatively expensive.

Together, they could accomplish things that neither could accomplish independently.

Unfortunately, the arrangement also introduced additional opportunities for failure that would not have existed in quite the same form had all the relevant capabilities been available to a single LLM instance.

One particularly frustrating failure involved authentication inside the test virtual machine.

I had given the testing instance standing authorization to manage the Accessibility permissions necessary for StageGuard development inside a designated disposable macOS virtual machine. This authorization was deliberately restricted to the guest: it did not extend to the physical Mac hosting the virtual machine. Within this established scope, there was no reason to repeatedly seek my discretionary approval for routine permission changes.

I had also repeatedly explained that the guest account had an empty password. When macOS presented an ordinary authentication dialog for an authorized operation, the testing instance only needed to leave the password field empty and press Enter. This fact was already documented in the project repository.

Nevertheless, when the testing instance attempted to grant Accessibility access to a newly compiled experimental application, it encountered an authentication dialog and wrongly concluded that my intervention was necessary. I had already explicitly confirmed that particular permission change as well.

The testing instance declared that it would not enter the credential. But submitting the dialog did not require typing a password. It had forgotten the very fact that made the apparent obstacle trivial to resolve.

It consulted the coordinating instance, which accepted that conclusion and subsequently asked me to perform the authentication.

Both instances had failed to retrieve the same relevant piece of information.

My suspicion is that this behavior arose partly from the combination of strong safety alignment and insufficient model capacity for critical reasoning in the relevant context. The testing instance appeared highly sensitive to the security implications of an authentication dialog, but insufficiently capable of distinguishing this particular VM-contained scenario from the generic class of (often physical) situations that warranted caution.

It recognized the superficial characteristics of a potentially sensitive operation without adequately reconciling them with the established authorization, the identity of the target environment, and the actual authentication procedure.

A related phenomenon has been studied under the heading of exaggerated safety behavior. Röttger et al.'s [*XSTest*](https://aclanthology.org/2024.naacl-long.301/) (2024) examines models' tendency to refuse benign requests that superficially resemble unsafe ones.

The problem was not caution itself. A more capable reasoner should be able to exercise the same caution while making those distinctions and respecting any genuinely binding restrictions.

This is, of course, a hypothesis about the cause of the behavior, not something I have experimentally isolated. The XSTest results concern a related class of failures, not this particular computer-use arrangement. Context retrieval, the model's reasoning capacity, and the interaction environment may all have contributed.

From the perspective of the internal arrangement, several things had happened: a tester encountered an apparent blocker, communicated it to a coordinator, and the coordinator reviewed and escalated it.

From my perspective, however, the situation was much simpler: **the agent had forgotten something I had repeatedly told it.**

The fact that the forgetting occurred across two LLM instances rather than within one did not make the experience any better.

Indeed, the internal coordination had provided an additional opportunity to catch the error, but that opportunity had been wasted.

This is where the siphonophore abstraction becomes useful. Instead of treating the incident primarily as a communication problem between two agents, we can treat it as a failure of the composite agent's ability to remember, reason about, and apply established knowledge.

That framing suggests somewhat different remedies.

## Designing an agent siphonophore

The following are some considerations that have emerged from working with this arrangement. They are not intended as a universal architecture for multi-LLM systems. Rather, they are ways of thinking about how a particular arrangement can preserve the desirable properties of an end-to-end agent.

### Divide responsibilities according to comparative advantage

The mere availability of several LLM instances does not imply that work should be distributed evenly among them.

In the StageGuard arrangement, asking the testing instance to conduct routine source-code research through a graphical browser would consume substantially more resources than assigning the same work to the coding instance.

Conversely, having the coding instance speculate extensively about native behavior when the testing instance could conduct a small decisive experiment would waste the advantage of having access to the target environment.

A useful division of responsibilities should account for capabilities, access, reliability, latency, and cost.

Importantly, these asymmetries need not be limited to external capabilities such as tool access. They can also be cognitive.

Different LLM instances may have substantially different capacities for reasoning, planning, interpreting instructions, maintaining context, and exercising judgment. Even instances of the same underlying model may operate with different reasoning budgets or amounts of available context.

An instance that is capable of executing a well-specified procedure may not be equally capable of critically evaluating whether that procedure is appropriate. Another instance may be able to make that evaluation reliably, despite lacking the tools to carry out the procedure itself.

This suggests that a siphonophore can distribute not only execution capabilities but also cognitive responsibilities.

A relatively inexpensive instance might perform routine operations, while a more capable reasoning instance handles ambiguous observations, architectural decisions, or consequential interpretations of instructions.

A practical example of heterogeneous model allocation can be found in Anthropic's article [*How we built our multi-agent research system*](https://www.anthropic.com/research/multi-agent-research-system) (2025), which describes an arrangement using Claude Opus 4 to coordinate research performed by Claude Sonnet 4 subagents. Their experience also illustrates the importance of accounting for the additional computational cost of coordination.

The important qualification is that assigning a constituent the role of coordinator or reviewer does not automatically endow it with the cognitive capacity necessary to fulfill that role.

The objective is not to keep every constituent busy. It is to make the collective effective.

### Preserve continuity across internal boundaries

An end-to-end agent would ordinarily regard finishing one step of a task as an opportunity to begin the next step.

In a siphonophore, however, that transition might involve sending a message to another LLM instance, waiting for a result, or transferring responsibility.

These boundaries can easily become unintended stopping points.

During StageGuard development, I repeatedly encountered situations in which the testing instance finished an assigned experiment, reported its result, and effectively stopped participating in the larger development loop. Sometimes the coordinating instance also treated the completion of the experiment as an occasion to suspend work, despite useful next steps being available.

Internally, the instances had completed their respective immediate assignments. Externally, the agent had prematurely stopped working.

This is not a phenomenon unique to my arrangement. In [*Why Do Multi-Agent LLM Systems Fail?*](https://arxiv.org/html/2503.13657) (2025), Cemri et al. develop a taxonomy of failure modes observed in several multi-agent frameworks. Premature termination is one of the explicitly identified categories.

It is therefore important to distinguish completion of a constituent's assignment from completion of the collective task.

A well-designed arrangement should make continuation across internal boundaries as natural as continuation between successive steps performed by a single instance.

### Shared knowledge is not necessarily collective knowledge

Suppose every constituent of a siphonophore has access to the same repository, documentation, and historical records.

Does that mean the siphonophore possesses the knowledge contained in those records?

In a weak sense, perhaps. In the operational sense that matters, not necessarily.

The authentication incident illustrates this distinction. The relevant information already existed. Making another copy of it would not, by itself, have solved the problem.

The important question was whether the information would reach the relevant constituent at the point where it needed to make a decision, and whether that constituent would correctly reason about its implications.

A siphonophore has additional ways to lose knowledge. The instance that discovers a lesson might differ from the instance that records it, which might in turn differ from the instance that subsequently needs it.

A useful knowledge-management mechanism must therefore address not just preservation and accessibility, but also delivery and retrieval at the relevant point of action.

Even successful retrieval is not necessarily sufficient. An instance can have the relevant instruction in its immediate context and still fail to recognize that the instruction applies to the situation it is facing.

The distinction between information being present and information being effectively used is already important in single-instance systems. For example, Liu et al.'s [*Lost in the Middle: How Language Models Use Long Contexts*](https://aclanthology.org/2024.tacl-1.9/) (2024) demonstrates that models' ability to use relevant information can depend substantially on where it appears in their input context.

Distributed execution adds another dimension to this problem: relevant information may not even be present in the context of the instance making the decision, despite being available somewhere within the collective.

Depending on the nature of the failure, the solution might involve better information routing, a more explicit procedure, or delegating the relevant judgment to a more capable reasoning instance.

One practical consequence is that when delegating a task, it can be worth explicitly carrying forward established decisions or constraints that are particularly consequential to that task, even when they are already documented elsewhere.

### Do not mistake multiple instances for independent verification

Having one LLM instance review another's work sounds like a natural advantage of a multi-LLM arrangement.

Sometimes it is. But multiplying the number of reviewers does not necessarily multiply the effectiveness of review.

In the authentication incident, the coordinating instance had an opportunity to challenge the testing instance's conclusion. Instead, it reproduced the same underlying mistake.

Both relied on an incomplete recollection of the situation. Neither consulted the relevant source of information before reaching its conclusion.

A review that independently consulted the governing documentation would have been meaningfully different from the original decision-making process.

The lesson is that independence should be considered in terms of **failure modes**, not merely the number of LLM instances involved.

There is substantial empirical evidence supporting this concern. Kim et al., in [*Correlated Errors in Large Language Models*](https://proceedings.mlr.press/v267/kim25e.html) (2025), evaluate more than 350 models and find considerable overlap in their errors. On one of their benchmark datasets, two models that both answered incorrectly selected the same wrong answer in 60% of such cases. Substantial error correlation persisted even among capable models from different providers and architectural families.

This concerns correlation between model errors even before we consider the effects of interaction.

Once LLM instances begin communicating, another mechanism becomes possible: one instance's incorrect conclusion can influence the reasoning of another.

Pitre et al.'s [*CONSENSAGENT*](https://aclanthology.org/2025.findings-acl.1141/) (2025) investigates inter-agent sycophancy, in which collaborating LLMs endorse one another's responses rather than evaluating them critically.

Similarly, Smit et al., in [*Should we be going MAD? A Look at Multi-Agent Debate Strategies for LLMs*](https://proceedings.mlr.press/v235/smit24a.html) (2024), find that the multi-agent debate strategies they evaluate do not consistently outperform simpler approaches such as self-consistency and ensembling. They also find that appropriately tuned debate arrangements can yield improvements, suggesting that the organization of the collaboration matters.

If two constituents use the same incomplete information, make the same assumptions, and employ similar reasoning procedures, their agreement may provide surprisingly little additional assurance.

This applies to cognitive limitations as well. If both instances are susceptible to the same reasoning failure, inserting a second instance into the decision process may provide little benefit unless it has access to better evidence, uses a meaningfully different procedure, or possesses greater relevant reasoning capacity.

For example, consider two possible ways of reviewing a reported test failure:

- Ask another LLM instance whether the first instance's interpretation sounds reasonable.
- Ask another LLM instance to examine the original test evidence independently and reconstruct the failure before comparing interpretations.

Both arrangements involve two LLM instances. The second, however, has a better prospect of catching mistakes that originated in the first instance's interpretation.

The important difference is not the number of reviewers, but what additional evidence or reasoning the review contributes.

A siphonophore does not necessarily become more intelligent merely by incorporating more LLM instances. Its internal organization determines whether their respective cognitive capabilities reinforce or merely duplicate one another.

### Keep internal limitations from becoming collective limitations

A constituent encountering a limitation does not necessarily mean that the siphonophore has encountered that limitation.

An instance might lack access to a file, an execution environment, a particular tool, or relevant context. Another instance might possess exactly what is missing.

But the missing resource might also be genuine model capacity.

An instance might be unable to diagnose a complicated failure, reconcile apparently conflicting instructions, or recognize the significance of an observation. Another instance may be capable of doing precisely that.

In such cases, the appropriate response is not necessarily to provide the original instance with more information or repeat its instructions more emphatically. It may be more effective to transfer the reasoning problem itself.

Before the collective concludes that it cannot proceed, its internal organization should allow it to determine whether the limitation is local to one constituent or genuinely applies to the arrangement as a whole.

This is particularly important when deciding whether to involve the human.

The human should not routinely have to mediate communication, redistribute tasks, reconcile internal misunderstandings, or supply information that another constituent already possesses.

Nor should the human routinely have to perform reasoning that another constituent could perform, merely because the constituent encountering the problem cannot perform it adequately.

Of course, genuine external boundaries still exist. Some actions require human authorization or intervention, and distributing work among LLM instances does not remove those requirements.

The point is to avoid manufacturing additional human dependencies merely because the agent's implementation is distributed.

## The limits of the abstraction

There are situations in which the internal organization of an agent siphonophore matters greatly.

If an arrangement is specifically designed to provide independent review, enforce separation of duties, contain failures, or restrict access to sensitive information, those internal distinctions should not be erased for the sake of simplicity.

Likewise, a collection of agents that pursue genuinely independent objectives should not automatically be regarded as one agent merely because they communicate with one another.

The boundary is functional and can depend on the task being considered. The same collection of LLM instances might act as independent contributors in one context and as a siphonophore in another.

Nor should an ordinary single-instance agent be regarded as an ideal that a siphonophore can never exceed. Single-instance agents have their own substantial limitations. A well-designed composite agent may overcome some of them through complementary capabilities, better context management, a more effective allocation of reasoning capacity, or genuinely independent observation.

External behavioral equivalence is a starting point for reasoning about the arrangement, not a ceiling on what it can achieve.

There is also no implication that constructing a siphonophore is always worthwhile. Communication overhead, context transfer, and coordination failures may outweigh the benefits of distributing the agent's functions.

The abstraction provides a useful criterion for identifying such overhead: if a single instance could accomplish the same undertaking with comparable quality, at lower cost and with fewer interruptions, then the distributed arrangement has not yet justified its additional complexity.

## Reasoning at the right level of abstraction

The distinction between one LLM instance and several is useful when reasoning about implementation. It is less obviously useful when reasoning about agency.

If several instances independently carry out their respective tasks end-to-end, we can reason about them as multiple contributors.

If they divide the responsibilities of what would otherwise be a single agent, we can reason about them as an agent siphonophore.

In the latter case, many of the apparent complexities of multi-agent systems become more tractable. Rather than immediately asking how agents should communicate, coordinate, supervise one another, or share knowledge, we can first ask what the collective is supposed to accomplish and which properties it needs to preserve.

The internal mechanisms can then be designed to support those properties.

When a new collaboration problem arises, we need not necessarily respond by adding another coordination protocol. We can instead ask which desirable property of an end-to-end agent has been lost across the internal boundary, and what mechanism would recover it.

Sometimes the answer will be better communication. Sometimes it will be better access to information. And sometimes it will simply be more capable reasoning, appropriately allocated within the collective.

The ultimate objective is not to make several LLM instances collaborate for its own sake.

It is to make them function together as a capable agent — preferably one more capable than any of its constituents.
