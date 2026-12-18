# AI agent reading list

_A curated reading list for engineers building AI agents, with an emphasis on coding agents._

Last reviewed December 17, 2026.

A small set of sources keeps resurfacing across much of the writing about AI agents. This list collects them for engineers building agents on large language models. It is a curated list, not a survey. Each entry explains what the source contributes and, where useful, how it was received: who relies on it, where the endorsement is qualified, and where the strongest objections come from.

The list opens with the practical design guides from Anthropic and OpenAI, which define how teams design agents in practice and give the vocabulary to build with. It then turns to the harness: everything around the model that makes it useful, from tools and memory to orchestration and verification. The term _harness engineering_ came into wide use in 2026, and the discipline builds on the guides' language.

The later sections cover the ideas and constraints that building agents depends on: reasoning, self-improvement, tool use, and memory. They also cover the model papers and agent systems that put those ideas into practice. Evaluation and security become essential the moment agents connect to production systems, and governance documents define the surrounding policy layer. Protocols connect agents to tools, data, codebases, and packaged expertise, and a short skill-authoring section collects the references for writing skills. A few books give the field a durable foundation.

> [!NOTE]
> Compiled with AI assistance and reviewed by the author, [@edsvo][edsvo]. Before relying on the claims, verify them against the linked sources.

## Contents

- [The engineering guides](#the-engineering-guides)
- [The harness](#the-harness)
- [Evaluation](#evaluation)
- [Foundational methods](#foundational-methods)
- [Model papers](#model-papers)
- [Agent architectures and systems](#agent-architectures-and-systems)
- [Safety and governance](#safety-and-governance)
- [Security](#security)
- [Protocols and standards](#protocols-and-standards)
- [Skill authoring](#skill-authoring)
- [The books](#the-books)
- [A note on the selection](#a-note-on-the-selection)
- [License](#license)

## The engineering guides

The section opens with provider guides from Anthropic and OpenAI, covering the same design space in different ways. Anthropic's guide is a taxonomy: three building blocks, five workflow patterns, and a clear distinction between workflows and agents. The taxonomy is framework-independent. Workflows fix control flow in code. Agents leave control flow to the model. OpenAI's guide is a build manual: three pillars (model, tools, and instructions), orchestration from a single agent to decentralized handoffs, the OpenAI Agents SDK, and guardrails on agent behavior.

The guides give the same advice: start with the simplest thing that works and add complexity only when it demonstrably helps. Read together, they give you the terms for naming an agent design and the path for building it. The rest of the section follows that vocabulary into production practice, tool design, and dissent.

### Building effective agents

_Erik Schluntz and Barry Zhang, Anthropic, December 2024._

Anthropic's [Building effective agents][anthropic-agents] defines a widely cited taxonomy of agent design. The taxonomy has three building blocks: an augmented _large language model_ (_LLM_), workflows, and agents. It also has five composable workflow patterns: prompt chaining, routing, parallelization, orchestrator-workers, and evaluator-optimizer. The post draws on Anthropic's experience building agents and working with dozens of teams.

It is a natural starting point for agent engineering. The workflows-versus-agents distinction and the five pattern names supply much of the vocabulary used in this list, and the OpenAI guide that follows covers the same design space from a different angle.

The reception was immediate. On December 20, 2024, the AI blogger Simon Willison wrote about the post in [Willison's Building effective agents][simon-willison]. He called it "the clearest practical guide to building systems that combine multiple LLM calls that I've seen anywhere." The regard is earned but qualified. The taxonomy comes from Anthropic's production experience, not from an empirically validated standard. Much later writing reads the sharp workflows-versus-agents binary as a spectrum, borrowing the post's vocabulary and softening the boundary.

### A Practical Guide to Building Agents

_OpenAI, April 2025; updated January 2026._

[A Practical Guide to Building Agents][openai-guide] is a builder-first guide organized around three agent pillars: model, tools, and instructions. It covers orchestration (single-agent systems, the manager pattern, and decentralized handoffs), guardrails, and the OpenAI Agents SDK. It defines an agent as a system that manages its own workflow execution. OpenAI's central advice is to start with a single agent and add multi-agent complexity only when the task demands it. The guide complements Anthropic's with operational and safety depth.

Read it alongside Anthropic's guide as a core provider document. Where Anthropic names the workflow patterns, OpenAI frames the same design space around pillars and orchestration. Together they cover much of what a team encounters.

### How we built our multi-agent research system

_Jeremy Hadfield et al., Anthropic, June 2025._

[How we built our multi-agent research system][anthropic-multi-agent] is the production account of the orchestrator-workers pattern. It describes how Anthropic's Research feature decomposes a query into parallel search tasks. Each subagent explores with its own context window, and a lead agent synthesizes the results. On Anthropic's internal research evaluation, the multi-agent system outperformed a single agent by 90.2%. It uses roughly 15 times the tokens of a chat interaction.

The post is Anthropic's primary production account of multi-agent systems and introduces the cost-performance framing that later entries discuss. It also names where the pattern fits poorly: coding tasks with shared state. That is the position Cognition takes.

### Effective context engineering for AI agents

_Prithvi Rajasekaran et al., Anthropic, September 2025._

Anthropic's [Effective context engineering for AI agents][context-engineering] develops _context engineering_: curating and maintaining the tokens that enter an LLM's context window. It builds directly on the Building effective agents taxonomy, arguing that context, not prompt wording, is the primary way to steer agent behavior. It treats context as a finite resource subject to [_context rot_][chroma-context-rot], the decline in response quality as the window fills. It lays out the long-horizon techniques that the harness section builds on: _compaction_ (condensing older context), structured note-taking, and subagents that isolate context.

The term predates the post: Walden Yan had used it in Don't Build Multi-Agents in June 2025. Anthropic's post gave it a detailed engineering treatment and helped establish the context-management vocabulary—compaction, subagent context isolation, just-in-time retrieval—used throughout this list.

### Writing effective tools for agents—with agents

_Anthropic, September 2025._

Anthropic's [Writing effective tools for agents][writing-tools] treats a tool as a contract between deterministic software and a non-deterministic agent. It argues that tools and _Model Context Protocol_ (_MCP_) servers are best designed for agents rather than for human developers. An agent might call a tool in unexpected ways or fail to understand it. It recommends prototyping early, building evaluations from realistic multi-step tasks, and using an agent such as Claude Code to refine tools against those evaluations. It summarizes five principles: choosing the right tools, namespacing them, returning meaningful context, optimizing token efficiency, and writing the descriptions and specifications as prompts.

The post fills the gap between the design guides and the protocol layer: it is about the tools an agent calls, not the agent loop or the transport. It is the practical companion to MCP in the protocols section.

### Don't Build Multi-Agents

_Walden Yan, Cognition, June 2025._

Cognition's [Don't Build Multi-Agents][dont-build-multi-agents] makes the dissenting case against multi-agent architectures. Walden Yan argues for a single-threaded agent with fully shared context. Multi-agent systems spread decision-making across isolated contexts, so conflicting assumptions compound. The case is grounded in Devin, the coding agent that Cognition builds, where write operations share state.

Anthropic's multi-agent post was published the next day, which Yan noted as coincidental. Readers take the dissent seriously but read it as task-specific. Yan returned to it in April 2026 in [Multi-Agents: What's Actually Working][multi-agents-working], reporting that Cognition had begun deploying multi-agent systems that work. He kept the objection to parallel writers and narrowed the claim. The patterns that work let multiple agents contribute intelligence as long as writes stay single-threaded. He reports that most real-world multi-agent setups use only read-only subagents that resemble tool calls rather than genuine collaboration.

### Building Effective Agents Cookbook

_Anthropic, GitHub repository, accessed December 2026._

The [Building Effective Agents Cookbook][agents-cookbook] holds minimal reference implementations of the workflows that the Building effective agents post describes.

The cookbook is a companion artifact rather than a separate argument: it shows the patterns in runnable form so the post's taxonomy can be compared with working code. Treat it as a teaching reference, not a production framework.

### 12 Factor Agents

_Dexter Horthy, HumanLayer, GitHub repository, accessed December 2026._

Dexter Horthy's [12 Factor Agents][12-factor-agents] turns the single-threaded preference into a practical checklist.

It is a practitioner checklist rather than an empirical study. Its value is as a concrete companion to Don't Build Multi-Agents and to the single-threaded designs discussed in this section.

## The harness

Where the engineering guides describe how to design an agent, harness engineering describes everything around the model that makes it useful in production. The harness includes the tools, memory, context management, orchestration, and verification loops that turn a capable model into a reliable tool. LangChain's definition is a working shorthand: an agent is a model plus a harness. The working claim in this section is that reliability comes from the model-harness system. The harness is where many practical gains are available, but its components are model-specific and can be absorbed as models improve.

Mitchell Hashimoto's post popularized the term in February 2026, and OpenAI and Anthropic adopted it within months. The following sources define the discipline and show what building a harness involves. The section closes with Anthropic's posts. Together the sources show the discipline's range: one predates the term itself, and another demonstrates how much harness design can change an outcome.

### My AI Adoption Journey

_Mitchell Hashimoto, mitchellh.com, February 2026._

[My AI Adoption Journey][hashimoto] gave the practice its name. Hashimoto, the HashiCorp co-founder who created Vagrant and Terraform, documents his transition to an AI-first workflow. He summarizes the recurring principle behind every fix that he made: when an agent makes a mistake, build a solution so it doesn't make that mistake again. The buildable solution—documentation, constraints, tools—is the harness. The habit of feeding every agent failure back into that environment is harness engineering.

The term originates in this post, and later harness engineering writing often treats it as a starting point. The practices themselves build on the earlier guides.

### Harness engineering: leveraging Codex in an agent-first world

_OpenAI, February 2026._

OpenAI's [Harness engineering: leveraging Codex in an agent-first world][openai-harness] is a detailed account of the discipline in practice. The post describes letting Codex agents generate and maintain an entire codebase. That work includes product code, tests, continuous integration configuration, developer tools, documentation, and even the scripts that manage the repository.

Humans work at a higher layer of abstraction: they prioritize work, translate user feedback into acceptance criteria, and validate outcomes. When an agent cannot complete a task, the team treats it as a signal of a missing tool, guardrail, or piece of documentation. The team then feeds that fix back into the repository.

It closes by arguing that building software still demands discipline, but more of that discipline appears in the scaffolding than in the code. The post reports that the team built the product in roughly one-tenth the time it would have taken by hand. That figure is the team's own estimate from a single internal beta, not a controlled benchmark.

### The Anatomy of an Agent Harness

_Vivek Trivedy, LangChain, March 2026._

Vivek Trivedy's [The Anatomy of an Agent Harness][anatomy] offers a working definition of the harness. It states the definition as an equation: an agent is a model plus a harness. It sharpens the equation with "if you're not the model, you're the harness."

The post derives the harness's components from what a raw model cannot do. Those components are system prompts, tools, memory, orchestration, compaction and context management, and verification loops. The post cites LangChain's own evidence: its coding agent rose from the top 30 to the top 5 on Terminal-Bench 2.0 by changing only the harness. The result is self-reported, not an independent evaluation.

The model-plus-harness formula repeats throughout this section.

### Harness engineering for coding agent users

_Birgitta Böckeler, martinfowler.com, April 2026._

Birgitta Böckeler's [Harness engineering for coding agent users][fowler-harness] is a detailed treatment of the topic. It also turns the wide _everything except the model_ definition into concrete coding-agent practice. Böckeler narrows the scope to coding agents.

She introduces the working vocabulary: _sensors_, the architecture fitness harness, the behavior harness, harness templates for common service topologies, and _harnessability_. Sensors are tests, linters, and other feedback mechanisms that report what an agent broke. Harnessability is the design quality that reduces the work of wrapping a codebase in a harness. A sidebar maps where harness engineering sits relative to the earlier post on context engineering.

The post appears in Martin Fowler's <cite>Exploring Generative AI</cite> series. It also warns that the harness is especially needed where it's hardest to build: in teams with accumulated technical debt.

### LLM Wiki

_Andrej Karpathy, gist.github.com, April 2026._

[LLM Wiki][llm-wiki] is a pattern for building knowledge bases with an agent. Rather than retrieve raw chunks at query time, the agent compiles sources into a persistent, interlinked set of Markdown files and keeps them current. The pattern has three layers: immutable raw sources, a wiki that the agent maintains, and a schema file defining structure and workflows. Three operations run against it: ingest, query, and lint.

That schema is the `AGENTS.md` or `CLAUDE.md` file telling the agent how to maintain the rest of the wiki. Karpathy's formulation is that Obsidian is the _integrated development environment_ (_IDE_), the LLM the programmer, and the wiki the codebase. He traces the lineage to Vannevar Bush's Memex (1945). The pattern is a disciplined form of the note-taking that Anthropic's long-running harness depends on.

As of November 2026, the gist shows 5,000+ stars. Independent implementations followed in Python and other languages, and the pattern is packaged as an unofficial skill in the Agent Skills format for Claude Code, Cursor, and Codex. Commenters describe running it for client work, codebase documentation, and research corpora. The pattern makes a claim that runs through this section: a maintained artifact around the model grows in value. A fresh prompt each time starts from nothing.

Three limits are worth naming. Karpathy scopes the pattern to moderate scale, where a plain index file replaces embedding-based retrieval.

More pointedly, the artifact can be correct and still go unused. One commenter ran a small controlled experiment on whether a saved decision carries into the next coding session. When the decision was written only to the wiki, it carried over in zero of eight runs. Adding prompt excerpts raised that to four of eight. Adding an edit-time rule gate raised it to seven of eight. Adding both reached eight of eight. In that experiment, a lesson that does not reach the point where the agent decides has no effect.

One commenter also argues that truth maintenance, not drafting, is the hard part. Models can leave pages outdated and fail to flag contradictions, so stale claims and false consistency can accumulate without being obvious.

### Effective harnesses for long-running agents

_Anthropic, November 2025._

Anthropic's first harness post, [Effective harnesses for long-running agents][anthropic-long-running], was published in November 2025, before the term came into wide use. It addresses the problem that a long-running coding agent loses memory across context windows. The harness adds an initializer agent that decomposes a product spec into a feature list, plus a coding agent that implements one feature at a time. The coding agent keeps a progress log and posts structured updates so each session continues where the last one ended. This post describes a context-reset technique that later harnesses build on.

This post describes a pattern for long-running agent harnesses that Anthropic's later harness-design post builds on.

### Harness design for long-running application development

_Prithvi Rajasekaran, Anthropic Labs, March 2026._

Prithvi Rajasekaran's [Harness design for long-running application development][anthropic-harness-design] is a detailed case study in how much harness design can change an outcome. Drawing on generative adversarial networks, Rajasekaran built a three-agent harness: a planner, a generator, and an evaluator.

The planner expands a short prompt into a product spec. The generator implements one feature per sprint, and the evaluator clicks through the running application with Playwright, grading each sprint against hard thresholds. Before any code is written, the generator and evaluator negotiate a sprint contract. On the same task, a solo agent produced an application that launched but was broken in how its parts were connected. The harnessed run produced a richer, working application. The harness run took about 6 hours and $200, against 20 minutes and $9 for the solo run.

The post's second half matters as much as the first. With Claude Opus 4.6, Rajasekaran removed the sprint construct, moved the evaluator to a single end-of-run pass, and kept the planner and evaluator. The lesson is that every harness component encodes an assumption about what the model cannot do, and those assumptions become outdated. His working rule is to retest the harness against each model release and strip away the components that are no longer needed.

Anthropic published it on its engineering blog. Together with the November 2025 post, it is a provider case study for harness design. It is a single-team, single-task comparison at roughly 20 times the cost, not a controlled benchmark.

## Evaluation

Evaluation is how harness engineering becomes measurable. The following sources cover how to design evaluations, compare agents under realistic budgets, benchmark long-horizon terminal work, and evaluate how tools, agents, and users interact.

### AI Agents That Matter

_Sayash Kapoor et al., TMLR, 2025._

Sayash Kapoor et al.'s [AI Agents That Matter][agents-matter] argues that agent evaluation needs to account for cost, reproducibility, and real-world utility, not only benchmark accuracy. It critiques common practices such as comparing agents without controlling for cost and reporting results that are hard to reproduce. It proposes a framework for evaluating agents under realistic budgets.

The paper challenges leaderboard-driven claims. Stanford's Engineering AI Agents course, as of its 2026 syllabus, assigns it in its first week. Its focus on cost and reproducibility complements the harness literature's emphasis on verification loops.

### Demystifying evals for AI agents

_Anthropic, January 2026._

Anthropic's [Demystifying evals for AI agents][demystifying-evals] is a practical guide to designing evaluations for agent systems. It covers task selection, grading rubrics, outcome versus trajectory evaluation, and the trade-offs between human, rubric-based, and model-based graders. It argues that evaluations are core infrastructure, not a final checkpoint.

The guide complements AI Agents That Matter with an implementation-oriented view: how to build the evaluation, not only why it matters. It is written from Anthropic's experience evaluating agents, so treat its recommendations as practitioner guidance rather than a controlled study.

### Terminal-Bench

_Mike A. Merrill et al., ICLR 2026._

Mike A. Merrill et al.'s [Terminal-Bench][terminal-bench] introduces Terminal-Bench 2.0, a benchmark of 89 hard, realistic tasks in terminal environments. Each task has a unique environment, a human-written solution, and tests for verification. When the paper was published, frontier systems scored below 65%.

A 2.1 revision in May 2026 fixed issues in 28 of the 89 tasks. The [Terminal-Bench 2.1 release post][terminal-bench-2-1] reports representative agent-model pairs scoring from 36.9% to 79.1% on the revised tasks. On 2.0, the same pairs scored from 37.8% to 76.0%. The benchmark has since been revised: the [Terminal-Bench blog][terminal-bench-blog] lists 3.0 (July 2026), 4.0 (August), and 4.1 (November).

The benchmark is designed to measure long-horizon terminal work rather than single-turn coding, which makes it a complement to SWE-bench. It is also a reminder that benchmark scores depend on the harness: the same model can perform differently under a different agent loop.

### τ²-Bench

_Victor Barres et al., ICML 2026._

Victor Barres et al.'s [τ²-Bench][tau2-bench] evaluates conversational agents in a dual-control environment, where the user as well as the agent can use tools to change a shared world. It models a telecom support domain as a cooperative, partially observable decision process. It adds a compositional task generator, a user simulator constrained by the environment, and error analysis that separates reasoning failures from communication and coordination failures.

The benchmark fills a gap that single-control benchmarks leave open. Many production agents, from technical support to booking, guide a user through actions rather than act alone. Performance is lower when agents move from no-user to dual-control settings, which makes the benchmark a measure of the coordination work that agent evaluations often miss.

## Foundational methods

The following sources begin with an overview of the field and then move through reasoning, retrieval, tool use, code-as-reasoning, and pipeline optimization. They are the methods and concepts that agent systems build on.

### LLM Powered Autonomous Agents

_Lilian Weng, June 2023._

Lilian Weng's [LLM Powered Autonomous Agents][weng] is an overview of agent architecture. Weng frames an agent as an LLM core with three surrounding components: planning, memory, and tool use.

Planning covers subgoal decomposition and reflection. Memory covers short-term context and long-term stores. Tool use covers external APIs and code execution. She shows how each component was assembled from earlier research. Written while she was at OpenAI, it is a common starting point for engineers.

The framing it named—planning, memory, and tool use—became a common vocabulary.

### Chain-of-Thought Prompting

_Jason Wei et al., Google Research, NeurIPS 2022._

Jason Wei et al.'s [Chain-of-Thought Prompting][cot] shows that prompting for intermediate reasoning steps improves performance. The gains appear on arithmetic, commonsense, and symbolic reasoning tasks.

It made reasoning visible and steerable. It is an ancestor of many patterns for thinking before acting in agents. Self-Consistency, which follows, extends it by sampling multiple reasoning paths.

### Self-Consistency

_Xuezhi Wang et al., Google Research, ICLR 2023._

Xuezhi Wang et al.'s [Self-Consistency][self-consistency] improves chain-of-thought by sampling multiple reasoning paths and selecting the most consistent answer. It reduces variance without additional training.

It remains a reference on sampling-based verification, a technique used in reasoning pipelines and some evaluator patterns. Read it alongside the earlier Chain-of-Thought entry, which supplies the reasoning traces it samples.

### ReAct

_Shunyu Yao et al., Princeton and Google Research, ICLR 2023._

Shunyu Yao et al.'s [ReAct][react] introduces the Thought-Action-Observation loop. It interleaves reasoning traces with tool-driven actions and shows that the combination outperforms either approach alone. The paper reports improvements on multi-hop question answering, fact verification, and interactive decision-making.

Many agent frameworks descend from this paper. Its loop is a common shape for agent reasoning. Reflexion, which follows, extends the loop with self-reflection across attempts.

### Tree of Thoughts

_Shunyu Yao et al., Princeton and Google Research, NeurIPS 2023._

Shunyu Yao et al.'s [Tree of Thoughts][tot] extends chain-of-thought into a tree search over multiple reasoning paths. It generates candidates, self-evaluates states, and backtracks from dead ends. On Game of 24, GPT-4 with chain-of-thought solves 4% of tasks, and with tree search it reaches 74%.

It remains a reference on planning and search-intensive reasoning, and it supports the argument that single-path reasoning is not enough. It builds on the earlier Chain-of-Thought entry, trading that method's simplicity for a larger inference budget.

### Reflexion

_Noah Shinn et al., Northeastern and Princeton, NeurIPS 2023._

Noah Shinn et al.'s [Reflexion][reflexion] introduces _verbal reinforcement learning_. Agents reflect on failures in natural language and store the reflections in episodic memory. They improve on subsequent attempts without weight updates. On HumanEval, the agents reach 91% `pass@1`, the share of problems their first generated solution solves. They reach 97% success on ALFWorld, above the ReAct baseline.

Reflexion made self-improvement through reflection a common pattern in agent harnesses. Read it alongside the earlier ReAct entry, whose baseline it improves on.

### Retrieval-Augmented Generation

_Patrick Lewis et al., Meta AI, NeurIPS 2020._

Patrick Lewis et al.'s [Retrieval-Augmented Generation][rag] introduces the retriever-reader architecture that grounds LLM outputs in external knowledge. It established a common approach to grounding outputs and reducing hallucination in knowledge-intensive tasks.

This paper is an early foundation for grounding. It predates tool-calling agents, so its grounding path is retrieval over external documents rather than tool use. Lost in the Middle, which follows, covers how models actually use the retrieved context.

### Lost in the Middle

_Nelson F. Liu et al., TACL, 2024._

Nelson F. Liu et al.'s [Lost in the Middle][lost-in-the-middle] shows that language models use long contexts unevenly. Information near the beginning and end of the context is recalled more reliably than information in the middle, even for models with large context windows. The effect persists across tasks and model families.

The paper is a primary source for context-engineering practices such as reordering, compaction, and retrieval. It is also a check on the assumption that a larger context window removes the need to curate what enters it.

### Gorilla

_Shishir G. Patil et al., UC Berkeley, NeurIPS 2024._

Shishir G. Patil et al.'s [Gorilla][gorilla] shows that LLMs can learn to call large sets of APIs accurately. It combines retrieval over API documentation with fine-tuning and introduces APIBench to measure API-call correctness. The resulting models outperform larger general-purpose models on API calls and are less prone to hallucinated arguments.

Gorilla addresses the gap between a model's parametric knowledge and rapidly changing APIs, a central problem for tool-using agents. It is a foundation for modern function calling, where API schemas and retrieval matter as much as the model's parametric knowledge.

### Program-Aided Language Models

_Luyu Gao et al., Carnegie Mellon, ICML 2023._

Luyu Gao et al.'s [Program-Aided Language Models][pal] demonstrates that offloading reasoning to executable Python code works. The model generates code instead of natural-language chains and runs it through a runtime. The paper reports accuracy gains on math benchmarks.

This paper is an early example of code-as-reasoning, the pattern behind code-writing agents and tool-use loops. The approach is not an agent loop: the model writes one program, and the runtime runs it.

### DSPy

_Omar Khattab et al., Stanford NLP, ICLR 2024._

[DSPy][dspy] is a programming model that replaces hand-crafted prompt templates with declarative modules and a compiler that optimizes entire pipelines automatically. A DSPy program declares signatures (input-output behavior) and composes them into modules (analogous to neural network layers). Teleprompters (optimizers) tune prompts and few-shot examples against a metric. After a few minutes of compilation, a few lines of DSPy outperform standard few-shot prompting by over 25% on GPT-3.5 and by 65% on Llama 2 13B Chat. The same programs beat pipelines built with expert-created demonstrations by up to 46%. The framework supports a broad ecosystem covering _retrieval-augmented generation_ pipelines, agent loops, and information extraction.

Its programming-not-prompting model is a common way to build maintainable agent systems. DSPy treats compilation as a replacement for manual prompt engineering, the same principle behind the harness section's emphasis on tooling over hand-tuned prompts.

## Model papers

These papers describe the models that agents depend on. The section opens with the architecture that started the Transformer era and then moves through pretraining and scaling to alignment, reasoning, and agentic training.

### Attention Is All You Need

_Ashish Vaswani et al., Google Brain, NeurIPS 2017._

Ashish Vaswani et al.'s [Attention Is All You Need][attention] introduces the Transformer architecture: self-attention, multi-head attention, and positional encoding. It displaced recurrent networks and became a foundation for many LLMs.

Written for machine translation, the architecture proved general. The encoder-only and decoder-only models that follow adapt it. It remains the architectural basis for the model papers that follow.

### BERT

_Jacob Devlin et al., Google, NAACL 2019._

Jacob Devlin et al.'s [BERT][bert] establishes bidirectional pretraining with masked language modeling. It enables deep contextual understanding and sets benchmarks across 11 natural language processing tasks.

Its encoder architecture still underpins many retrieval and classification components in agent systems. Read it alongside the GPT-3 entry that follows to compare encoder-only and decoder-only designs.

### Language Models are Few-Shot Learners

_Tom B. Brown et al., OpenAI, NeurIPS 2020._

Tom B. Brown et al.'s [Language Models are Few-Shot Learners][gpt3] demonstrates that scaling to 175 billion parameters enables in-context learning from a few examples. It helped establish the foundation-model approach.

The paper made task-specific fine-tuning optional and established in-context learning as a usable interface. Chinchilla, which follows, qualifies that scaling story: parameter count alone was not the whole recipe.

### Chinchilla

_Jordan Hoffmann et al., DeepMind, NeurIPS 2022._

Jordan Hoffmann et al.'s [Chinchilla][chinchilla] shows that most large language models were undertrained relative to their size. By scaling parameters and training data together, it derives compute-optimal training recipes and finds that a 70-billion-parameter model trained on more tokens can outperform a 280-billion-parameter model.

It is the companion to the GPT-3 scaling story: bigger models help, but data and compute allocation matter as much as parameter count. Its lesson concerns training budgets rather than agent interfaces, so read it alongside the earlier GPT-3 entry as background to the model papers in this section.

### Training Language Models to Follow Instructions with Human Feedback

_Long Ouyang et al., OpenAI, NeurIPS 2022._

Long Ouyang et al.'s [Training Language Models to Follow Instructions with Human Feedback][instructgpt] introduces _reinforcement learning from human feedback_ (_RLHF_). RLHF combines supervised fine-tuning, reward modeling, and _proximal policy optimization_ (_PPO_) to align models with human intent. It is the method behind ChatGPT and many instruction-tuned models.

The paper established the three-stage RLHF pipeline that became the template for instruction-tuned assistants. Later methods such as _direct preference optimization_ (_DPO_), which follow, replace the reward-model and reinforcement stages with a direct classification objective, but this paper remains the reference for the original approach.

### Direct Preference Optimization

_Rafael Rafailov et al., Stanford, NeurIPS 2023._

Rafael Rafailov et al.'s [Direct Preference Optimization][dpo] introduces DPO, a method that replaces the reward-modeling stage of RLHF with a direct classification objective on preference pairs. The paper reports that it is simpler and more stable to train than PPO-based RLHF and avoids fitting a separate reward model.

DPO became a common alignment method. When comparing alignment approaches, read it alongside the original RLHF paper.

### Constitutional AI

_Yuntao Bai et al., Anthropic, December 2022._

Yuntao Bai et al.'s [Constitutional AI][constitutional-ai] replaces heavy human feedback with AI self-critique guided by a written constitution. The paper reports that it reduces reliance on human labelers and maintains alignment.

Constitutional AI made written behavior rules a central mechanism for alignment training. Model specs and agent constitutions follow the same pattern. It builds on the preference-based training of the earlier InstructGPT paper, replacing much of the human feedback with AI feedback.

### DeepSeek-R1

_DeepSeek-AI, January 2025._

DeepSeek-AI's [DeepSeek-R1][deepseek-r1] shows that reinforcement learning alone can produce reasoning. Its first experiment, DeepSeek-R1-Zero, trains a base model with no labeled examples, and behaviors such as verification, reflection, and backtracking emerge on their own. The released model adds a small cold-start dataset and a multi-stage pipeline. It matches OpenAI's o1 on math, code, and general reasoning benchmarks. It scores 79.8% `pass@1` on the 2024 American Invitational Mathematics Examination, against 79.2% for o1.

The open weights and distillation recipe helped launch a series of open reasoning models, making trained reasoning a common layer beneath agent harnesses.

### Kimi K2

_Kimi Team, July 2025._

The Kimi Team's [Kimi K2: Open Agentic Intelligence][kimi-k2] introduces a mixture-of-experts model with 1 trillion total parameters and 32 billion active parameters. It was pretrained on 15.5 trillion tokens with the MuonClip optimizer, which clips attention logits to keep training stable. Post-training uses a large-scale agentic data synthesis pipeline and a joint reinforcement learning stage in real and synthetic environments.

Kimi K2 adds an open-weight agentic model to this section. The Kimi Team reports state-of-the-art results among open non-reasoning models on agentic benchmarks, including 66.1 on τ²-Bench and 65.8 on SWE-bench Verified. It is a case study in training a model for tool use rather than treating agentic ability as an emergent side effect.

## Agent architectures and systems

These sources describe agent architectures and systems: a cognitive architecture for language agents, coding and simulation systems, memory and lifelong-learning designs, and an empirical analysis of why multi-agent systems fail. The section closes with a fixed pipeline that tests how much architecture the work actually requires.

### Cognitive Architectures for Language Agents

_Theodore Sumers et al., TMLR, 2024._

Theodore Sumers et al.'s [Cognitive Architectures for Language Agents][coala] introduces _cognitive architectures for language agents_ (_CoALA_), a framework organized around memory modules, action spaces, and a decision-making loop. It separates working memory, episodic memory, semantic memory, and procedural memory. It maps them to agent capabilities.

CoALA gives a vocabulary for comparing agent designs and for reasoning about memory, planning, and action. It is an abstraction over individual agent systems, and it pairs well with the memory-focused systems in this section.

### SWE-agent

_John Yang et al., Princeton, NeurIPS 2024._

John Yang et al.'s [SWE-agent][swe-agent] introduces the _agent-computer interface_, the boundary through which an agent perceives and acts on a computer. It gives an agent a purpose-built shell for viewing, editing, and testing files, and, as of December 2026, many coding agents have adopted that design. SWE-bench, the software engineering benchmark that it was built for, evaluates these agents.

As of December 2026, the _agent-computer interface_ term has spread beyond software engineering, and later work on _graphical user interface_ and computer-use agents adopts it for the same purpose.

### OpenHands

_Xingyao Wang et al., ICLR 2025._

Xingyao Wang et al.'s [OpenHands][openhands] is an open platform for AI software developers. It gives an agent a sandboxed runtime with a shell, a code editor, a browser, and a shared file system. It also supplies an evaluation harness across software engineering, web browsing, and general assistant tasks. It is released under the MIT license and is built as a community project.

OpenHands is the systems counterpart to SWE-agent: where SWE-agent defines the agent-computer interface, OpenHands packages that interface into a reusable platform. It is also a reference for how much of a coding agent is infrastructure rather than model behavior.

### Generative Agents

_Joon Sung Park et al., Stanford, User Interface Software and Technology, 2023._

Joon Sung Park et al.'s [Generative Agents][gen-agents] is a multi-agent simulation. It populates a virtual town with 25 agents exhibiting believable social behavior. An append-only memory stream, a three-factor retrieval function, reflection, and planning drive the behavior.

The paper is a primary reference on agent memory, and the architecture that it describes—memory stream, three-factor retrieval, reflection, and planning—supplies vocabulary used by later agent designs. MemGPT and Voyager, which follow, develop the memory and skill-library themes.

### MemGPT

_Charles Packer et al., University of California, Berkeley, October 2023._

Charles Packer et al.'s [MemGPT][memgpt] imports virtual memory from operating systems. The context window acts as main memory, and the agent pages information to external storage through self-directed function calls, so a fixed-context model behaves as if its memory were unbounded. Interrupts manage control flow between the agent and the user. On document analysis and multi-session chat, the design sustains interaction far beyond the underlying window.

The paper is a primary reference on agent memory management, and its system later became the Letta platform.

### Voyager

_Guanzhi Wang et al., NVIDIA, Caltech, and UT Austin, Transactions on Machine Learning Research, 2024._

Guanzhi Wang et al.'s [Voyager][voyager] is an early LLM-powered embodied lifelong learning agent in Minecraft. It combines an automatic curriculum, a growing skill library of executable code, and iterative prompting with environment feedback. It collects 3.3 times as many unique items and reaches tech tree milestones up to 15.3 times faster than the prior state of the art.

It's a source for lifelong learning and skill libraries, the pattern that carries agent capabilities across sessions and is packaged as Agent Skills.

### Why Do Multi-Agent LLM Systems Fail?

_Mert Cemri et al., NeurIPS, 2025._

Mert Cemri et al.'s [Why Do Multi-Agent LLM Systems Fail?][mast] introduces the _Multi-Agent System Failure Taxonomy_, built from more than 1,600 annotated execution traces across seven frameworks. It identifies 14 failure modes in three categories: system design, inter-agent misalignment, and task verification.

The paper reports failure rates between 41% and 86.7% on the systems it studies. It argues that many failures require structural redesign rather than better prompts, and it contributes a systematic failure-mode study to the Anthropic-versus-Cognition debate.

### Agentless

_Chunqiu Steven Xia et al., FSE 2025._

Chunqiu Steven Xia et al.'s [Agentless][agentless] asks how much of software-engineering agent performance comes from the agent architecture. It replaces the agent loop with a fixed three-phase pipeline: localize the files and code that need changing, generate candidate patches, and validate them with tests. The model does not choose its own actions or operate complex tools.

Agentless resolved 32% of SWE-bench Lite issues at $0.70 per issue, the best result among open-source agents at the time. That makes it a clear empirical test of agent complexity in this section: a baseline to compare against before adding another loop or tool.

## Safety and governance

These documents frame how agents are governed, from provider policy to independent and legal frameworks. The provider documents come first. OpenAI and Anthropic cover production governance and trustworthy practice. Anthropic's Responsible Scaling Policy covers frontier development. OpenAI's Model Spec covers model behavior. The _National Institute of Standards and Technology_ (_NIST_) supplies an independent risk vocabulary through its AI Risk Management Framework, and the EU AI Act sets the binding legal baseline. Read together, they are the policy layer around a production agent.

### Practices for Governing Agentic AI Systems

_OpenAI, December 2023._

OpenAI's [Practices for Governing Agentic AI Systems][openai-governance] is a governance framework for deploying agents responsibly. It covers oversight hierarchies, human-in-the-loop escalation, and evaluation protocols. It also covers risk management, including tool risk ratings and output validation. Monitoring and guardrail patterns, including LLM-based classifiers and rule-based filters, complete the framework.

It is concrete provider guidance on production governance, a source to consult when an agent is about to touch real systems. Read it alongside the Trustworthy Agents in Practice entry that follows for a second provider's account.

### Trustworthy Agents in Practice

_Anthropic, April 2026._

Anthropic's [Trustworthy Agents in Practice][anthropic-trustworthy] sets out five principles for trustworthy agents: keeping humans in control, aligning with human values, securing agents' interactions, maintaining transparency, and protecting privacy. It applies them to product decisions—permissions and approvals, defenses against prompt injection, and choices about which tools and data an agent can reach.

It complements the governance guide with a focus on security and privacy. Together they cover the provider-side guardrail layer, though neither is a substitute for independent security review.

### Responsible Scaling Policy

_Anthropic, 2023; updated through version 3.4 in July 2026._

Anthropic's [Responsible Scaling Policy][anthropic-rsp] defines the framework for assessing and mitigating risks across four AI Safety Levels. It covers deployment thresholds, evaluation requirements, security measures, and governance processes. The original September 2023 policy has been refined continuously through version 3.4.

It is the reference document for Anthropic's frontier deployment thresholds. Read it alongside the AI Risk Management Framework entry that follows for an independent risk vocabulary.

### Model Spec

_OpenAI, May 2024; updated October 2026._

OpenAI's [Model Spec][model-spec] is the behavioral constitution for OpenAI models. It covers instruction following, refusals, and safety boundaries. It also covers the design assumptions shaping how agents built on OpenAI models behave.

It describes the intended guardrails in the model layer, before any agent code is written. Read it alongside the earlier Responsible Scaling Policy entry: the policy governs deployment decisions, whereas the Model Spec governs model behavior.

### AI Risk Management Framework

_NIST, 2023; Generative AI Profile, 2024._

NIST's [AI Risk Management Framework][nist-ai-rmf] is a voluntary framework for managing AI risk across design, development, deployment, and use. It organizes the work into four functions: Govern, Map, Measure, and Manage. The 2024 Generative AI Profile adds risks specific to generative systems, including hallucination, information integrity, and data privacy.

The framework supplies an independent vocabulary for the governance layer that each provider's policies describe from the provider's own point of view. It provides an organizing structure for enterprise AI risk programs.

### EU AI Act

_European Union, 2024._

The [EU AI Act][eu-ai-act] is the European Union's binding regulation for AI systems, organized around risk tiers. It bans a small set of practices, sets obligations for general-purpose models, and imposes transparency duties on limited-risk systems. For high-risk uses, it sets requirements that include risk management, data governance, human oversight, and post-market monitoring. As of December 2026, the obligations for high-risk systems are scheduled to phase in through 2027.

It is the legal baseline that provider governance documents do not cover. For teams deploying agents in the European Union, it turns parts of the safety discussion into compliance requirements. Before relying on a date, check the implementation timeline because the schedule can be amended.

## Security

Security is the part of production readiness that governance documents cover only at a high level. These sources describe the main agent-specific attack path, the design patterns that constrain it, and a concrete system designed to enforce those constraints. The section closes with a checklist for threat modeling and review.

### The lethal trifecta for AI agents

_Simon Willison, simonwillison.net, June 2025._

Simon Willison's [lethal trifecta][lethal-trifecta] describes the combination that enables prompt-injection data theft: access to private data, exposure to untrusted content, and the ability to communicate externally. An agent that combines all three can be tricked into sending private data to an attacker.

The post is a threat-model heuristic rather than a complete defense. Its practical advice is to remove at least one of the three conditions and to treat prompt injection as an architectural problem, not a prompt-writing problem.

### Design Patterns for Securing LLM Agents against Prompt Injections

_Luca Beurer-Kellner et al., June 2025._

Luca Beurer-Kellner et al.'s [Design Patterns for Securing LLM Agents against Prompt Injections][prompt-injection-patterns] proposes six architectural patterns for agents that handle untrusted input. The patterns include the Action-Selector, Plan-Then-Execute, and Dual LLM designs. Each constrains what untrusted content can influence and trades some utility for security.

The paper is a concrete complement to the lethal-trifecta heuristic: it turns the heuristic into specific architectures. The trade-offs are explicit, and the authors acknowledge that provable resistance often requires narrowing what the agent can do.

### Defeating Prompt Injections by Design

_Edoardo Debenedetti et al., March 2025._

Edoardo Debenedetti et al.'s [Defeating Prompt Injections by Design][camel-prompt-injection] presents CaMeL, a system layer designed to protect an agent when the underlying model is vulnerable to prompt injection. CaMeL extracts control and data flow from the trusted user query, so untrusted data retrieved by the model cannot alter the program flow. The system adds capabilities that enforce security policies when tools are called. Those capabilities are designed to block exfiltration of private data over unauthorized flows. The paper reports that CaMeL solves 77% of tasks in [AgentDojo][agentdojo] with provable security, against 84% for an undefended system.

The result is a concrete architecture rather than a checklist, and the utility cost is explicit. It belongs with the design-patterns paper as the system-level answer to the lethal trifecta.

### OWASP Top 10 for LLM Applications

_OWASP, 2025._

The [OWASP Top 10 for LLM Applications][owasp-llm-top-10] catalogs the main security risks for LLM systems, including prompt injection, sensitive information disclosure, supply chain risks, data poisoning, and excessive agency. It maps each risk to mitigation guidance and examples.

It is a checklist rather than an agent-specific design method, but it is a baseline for threat modeling and security review. Use it alongside the lethal-trifecta heuristic and the design-patterns paper.

## Protocols and standards

The following standards define how agents reach the world beyond their context window. The Model Context Protocol connects an assistant to tools and data. The Agent2Agent Protocol lets independent agents discover and coordinate with each other. The Agent Client Protocol connects editors and IDEs to coding agents. The `AGENTS.md` file defines how a coding agent learns what a codebase requires, and Agent Skills package reusable expertise that any agent can load and apply. Where the safety section addresses what agents can do, the standards define how agents connect.

### Model Context Protocol

_Anthropic, November 2024._

Anthropic's [Model Context Protocol][mcp] is the open protocol that standardizes how assistants connect to tools, data sources, and services. It uses a client-server architecture. As of December 2026, it is a common standard for agent-tool integration, adopted by OpenAI, Google, and major IDEs. Anthropic donated it to the Agentic AI Foundation, a directed fund under the Linux Foundation, in December 2025. It is stewarded alongside the Agent2Agent Protocol. The specification defines transports, resource templates, tool annotations, and security boundaries.

Despite that adoption, the specification is an interface standard rather than a safety mechanism. Designing tools for agents and constraining what those tools can reach remain separate problems. The earlier [Writing effective tools for agents][writing-tools] entry and the [Security](#security) section address those layers.

### Agent2Agent Protocol

_Google, April 2025._

Google's [_Agent2Agent Protocol_ (_A2A_)][a2a] is an open protocol for communication between independent agents. Each agent publishes an _Agent Card_, a machine-readable description of its skills and endpoints. Client agents delegate tasks through a defined lifecycle with streaming updates.

In June 2025, Google donated the protocol to the Linux Foundation. The protocol reached a stable v1.0 in March 2026. The Agentic AI Foundation hosts it alongside the Model Context Protocol and the `AGENTS.md` file. It fills the layer MCP does not: where MCP connects an agent to tools and data, A2A lets agents discover each other and hand work across frameworks and organizational boundaries.

### The `AGENTS.md` file

_OpenAI, August 2025._

The [`AGENTS.md` file][agents-md] is a lightweight convention for repository-level instructions that coding agents can discover and follow. It covers conventions, architecture decisions, testing requirements, and workflows. Cursor, Windsurf, GitHub Copilot, and other agentic coding tools support it as of December 2026. OpenAI contributed it to the Agentic AI Foundation as a founding project in December 2025, alongside the Model Context Protocol and Block's goose.

If no `CLAUDE.md` or `CLAUDE.local.md` file is present, then Claude Code can also read the `AGENTS.md` file. To load both files, in the <b>Project instructions</b> setting, select `claude-md-and-agents-md`. As of December 2026, reading the `AGENTS.md` file directly requires Claude Code v2.1.277 or later.

It's a convention for telling an agent how a specific codebase works. The file makes those instructions discoverable to agents.

### Equipping agents for the real world with Agent Skills

_Barry Zhang, Keith Lazuka, and Mahesh Murag, Anthropic, October 2025._

Anthropic's [Equipping agents for the real world with Agent Skills][agent-skills] introduces _Agent Skills_: folders of instructions, scripts, and resources that an agent discovers and loads on demand. A skill centers on a `SKILL.md` file whose frontmatter carries a name and description.

The format rests on _progressive disclosure_. Metadata loads at startup. The body loads when a task triggers the skill. Bundled references and executable scripts load only as needed.

Scripts offload deterministic work from token generation to code. In December 2025, Anthropic published the [Agent Skills specification][skills-spec] as an open standard.

The post is also the entry point to the craft of building skills. The [Skill authoring](#skill-authoring) section collects the references for writing skills.

On October 16, 2025, Simon Willison wrote in [Claude Skills are awesome, maybe a bigger deal than MCP][willison-skills] that skills are simple because the model and its harness handle the hard parts. By the time Anthropic published the standard, Microsoft had already adopted Agent Skills in Visual Studio Code and GitHub. As of December 2026, Cursor, goose, Amp, and OpenCode support the format. In October 2026, Anthropic donated the standard to the Agentic AI Foundation, which already stewards MCP, A2A, and the `AGENTS.md` file. The Agent Skills standard joined those projects as a shared interface, so reusable capability can move between harnesses that support the format.

### Agent Client Protocol

_Zed Industries, August 2025._

The [_Agent Client Protocol_ (_ACP_)][acp] standardizes communication between code editors and coding agents. It uses JSON-RPC over standard input and output, and it follows the design of the Language Server Protocol: an editor implements the client once, and any conforming agent can plug in. It supports local and remote agents, streamed responses, and permission requests.

It fills the layer that MCP and A2A leave open. MCP connects an agent to tools and data, A2A connects independent agents, and ACP connects the editor to the agent that works inside it. Zed introduced ACP with Gemini CLI. As of December 2026, other editors and agents have adopted the protocol.

## Skill authoring

The protocols section defines what a skill is. This section collects the references for writing skills.

The section opens with two best-practice guides, one from the Agent Skills standard and one from Anthropic. The following entries cover the harness documentation, the prompt guides, and the context research. The discipline matches the preceding engineering guides: start from evaluation, structure for growth, and iterate against how the agent actually uses the skill.

### Best practices for skill creators

_Agent Skills, accessed November 2026._

The Agent Skills standard's [Best practices for skill creators][skills-creation] covers how to structure a skill, write a description that triggers reliably, and stay within context budgets.

It is the normative reference for the portable format. Guidance here travels across harnesses. Harness-specific fields and invocation rules belong in the Claude Code and Codex documentation entries that follow.

### Skill authoring best practices

_Anthropic, accessed November 2026._

Anthropic's [Skill authoring best practices][anthropic-skill-authoring] is the provider's companion to the standard's guide. It covers the same ground from Anthropic's perspective, and Anthropic's `skill-creator` tooling adds testing and benchmarking.

Read the two best-practice guides together. The standard's guide sets the portable baseline. Anthropic's adds detail tuned to the Claude Code harness. Where the two differ, follow the standard for a skill meant for multiple harnesses.

### Claude Code documentation

_Anthropic, accessed November 2026._

[Claude Code documentation][claude-code-docs] is the reference for the Claude Code harness, which loads the skills captured in the [system_prompts_leaks corpus][system-prompts-leaks]. It covers skills, plugins, hooks, subagents, output styles, settings, and permissions. Read it alongside the Claude Code captures in that corpus to compare the documented behavior with the captured prompts. It is the source of record for frontmatter fields such as `when_to_use` and `disable-model-invocation`. Both fields are Claude Code extensions, not part of the portable Agent Skills specification, so leave them out of a skill meant for other harnesses.

The documentation is versioned and official, whereas the captured prompts are third-party snapshots that can lag or vary by release. Read the documentation as the source of record and the captures as evidence of deployed behavior.

### OpenAI Codex documentation

_OpenAI, accessed November 2026._

[Codex documentation][codex-docs] is the equivalent reference for the Codex harness. It covers skills, the `AGENTS.md` file, and the configuration files that carry user-interface metadata and invocation policy, including the `agents/openai.yaml` file. Read it alongside the Codex captures in the same corpus. The documentation confirms which frontmatter fields and invocation rules the harness actually supports.

As with the Claude Code documentation, the Codex documentation is the source of record. Configuration formats and invocation rules can change between releases, so verify against the version in use.

### Prompt engineering guides

_Anthropic and OpenAI, accessed November 2026._

The [Anthropic prompt engineering guide][anthropic-prompting] and the [OpenAI prompt engineering guide][openai-prompting] are the references for the prose inside a skill. This entry pairs them because they cover the same material from different providers. A skill is prompt engineering with a loading strategy.

The description is a routing prompt. The body is a procedure. The references are just-in-time context.

Read them for structured prompts, examples, roles, and output formats. Both are provider-specific, so treat their recommendations as defaults to test rather than universal rules.

Used together, they cover the two halves of a skill's prose: the description that decides whether the skill loads and the body that tells the agent what to do after the skill loads. Neither guide is a substitute for testing the skill itself.

### Context rot

_Chroma, 2025._

Chroma's [Context rot][chroma-context-rot] provides evidence for progressive disclosure. It shows that model performance degrades as the input grows, even when the added content is relevant. That finding is the argument for the loading order. Load metadata first, the body when a task triggers the skill, and references only when the task needs them. The report is practitioner research from a vendor, not a peer-reviewed study. The context-engineering entry in the harness section cites the same effect, and the finding explains why the loading order matters.

The practical implication is a budget discipline, not a claim that shorter is always better: load each section only when it contributes to the task. Because the report is vendor research, test the effect on your target model rather than assuming a fixed threshold.

## The books

If the papers give the field its immediate ideas, these books give it a durable foundation. <cite>AI Engineering</cite> is the practitioner's guide to the full lifecycle of building and running these systems. <cite>Artificial Intelligence: A Modern Approach</cite> is a standard AI textbook, which rigorously treats the concepts that agents build on. <cite>AI Snake Oil</cite> is the skeptical account: it separates real advances from claims that do not hold up.

<cite>AI Engineering</cite> and <cite>Artificial Intelligence: A Modern Approach</cite> are for building and understanding. <cite>AI Snake Oil</cite> is for judgment. All are intended to outlast any single generation of tools.

### AI Engineering

_Chip Huyen, O'Reilly, December 2024._

Chip Huyen's [<cite>AI Engineering</cite>][huyen-ai] is a comprehensive guide to the full lifecycle of production AI systems. It covers data curation, model selection, evaluation, deployment, monitoring, and continual learning. It covers prompt engineering, retrieval-augmented generation, agent architectures, and the metrics that matter for agentic systems.

It was the most-read book on the O'Reilly platform in 2025, according to the author. Read it alongside <cite>Artificial Intelligence: A Modern Approach</cite> and <cite>AI Snake Oil</cite>, which follow, for the textbook and critical perspectives.

### Artificial Intelligence: A Modern Approach

_Stuart Russell and Peter Norvig, fourth edition, 2020, Pearson._

Stuart Russell and Peter Norvig's [<cite>Artificial Intelligence: A Modern Approach</cite>][aima] is a standard AI textbook. It covers search, planning, knowledge representation, probabilistic reasoning, reinforcement learning, and natural language processing. The chapters on search, planning, and multi-agent systems remain directly relevant to agent architecture.

Its breadth makes it a reference rather than a tutorial. The book predates LLM agents, so it supplies the classical framing—search, planning, decision processes—rather than recipes for language-model agents.

### AI Snake Oil

_Arvind Narayanan and Sayash Kapoor, Princeton University Press, 2024._

Arvind Narayanan and Sayash Kapoor's [<cite>AI Snake Oil</cite>][ai-snake-oil] separates genuine advances in AI from claims that do not hold up. It divides the field into three categories: advances in capabilities, services that might or might not work, and speculative promises about the future. The authors are critical of predictive systems used for hiring, policing, and criminal risk. They are also skeptical of claims about near-term artificial general intelligence.

The book is the critical counterpoint to the capability claims elsewhere in this list, and it pairs naturally with the authors' [AI Agents That Matter][agents-matter]. It gives readers a vocabulary for asking what a system actually predicts and whether the evidence supports the claim.

## A note on the selection

This is a curated collection, not a systematic survey. Sources were selected from the reading lists of the Stanford and Berkeley courses cited here, recurring citations in provider engineering guides, and practitioner reading lists. Inclusion means a source contributes a distinct idea or is widely relied on. That does not mean every claim in the source has been independently replicated. Where a claim depends on a provider's own benchmark or deployment, the entry identifies it as such. Reception notes are the author's assessment of a source's standing and limitations unless a linked source is named. Entries receive more space when they directly concern coding agents; foundational papers and reference documents are kept shorter.

Stanford's [Engineering AI Agents][cs329z] course, as of its 2026 syllabus, assigns many of the sources here. UC Berkeley's [Large Language Model Agents][berkeley-mooc] course, as of its 2024 syllabus, assigned several across its overview, coding, robotics, and safety weeks. That course is a _massive open online course_.

[edsvo]: https://github.com/edsvo "edsvo"
[anthropic-agents]: https://www.anthropic.com/engineering/building-effective-agents "Building effective agents"
[simon-willison]: https://simonwillison.net/2024/Dec/20/building-effective-agents/ "Building effective agents"
[openai-guide]: https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/ "A Practical Guide to Building Agents"
[anthropic-multi-agent]: https://www.anthropic.com/engineering/multi-agent-research-system "How we built our multi-agent research system"
[context-engineering]: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents "Effective context engineering for AI agents"
[chroma-context-rot]: https://research.trychroma.com/context-rot "Context Rot: How Increasing Input Tokens Impacts LLM Performance"
[writing-tools]: https://www.anthropic.com/engineering/writing-tools-for-agents "Writing effective tools for agents—with agents"
[dont-build-multi-agents]: https://cognition.com/blog/dont-build-multi-agents "Don't Build Multi-Agents"
[multi-agents-working]: https://cognition.com/blog/multi-agents-working "Multi-Agents: What's Actually Working"
[agents-cookbook]: https://github.com/anthropics/claude-cookbooks/tree/main/patterns/agents "Building Effective Agents Cookbook"
[12-factor-agents]: https://github.com/humanlayer/12-factor-agents "12 Factor Agents"
[hashimoto]: https://mitchellh.com/writing/my-ai-adoption-journey "My AI Adoption Journey"
[openai-harness]: https://openai.com/index/harness-engineering/ "Harness engineering: leveraging Codex in an agent-first world"
[anatomy]: https://www.langchain.com/blog/the-anatomy-of-an-agent-harness "The Anatomy of an Agent Harness"
[fowler-harness]: https://martinfowler.com/articles/harness-engineering.html "Harness engineering for coding agent users"
[llm-wiki]: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f "LLM Wiki"
[dspy]: https://arxiv.org/abs/2310.03714 "DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines"
[anthropic-long-running]: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents "Effective harnesses for long-running agents"
[anthropic-harness-design]: https://www.anthropic.com/engineering/harness-design-long-running-apps "Harness design for long-running application development"
[agents-matter]: https://arxiv.org/abs/2407.01502 "AI Agents That Matter"
[demystifying-evals]: https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents "Demystifying evals for AI agents"
[terminal-bench]: https://arxiv.org/abs/2601.11868 "Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces"
[terminal-bench-2-1]: https://www.tbench.ai/blog/terminal-bench-2-1 "Terminal-Bench 2.1"
[terminal-bench-blog]: https://www.tbench.ai/blog "Terminal-Bench blog"
[tau2-bench]: https://arxiv.org/abs/2506.07982 "τ²-Bench: Evaluating Conversational Agents in a Dual-Control Environment"
[weng]: https://lilianweng.github.io/posts/2023-06-23-agent/ "LLM Powered Autonomous Agents"
[cot]: https://arxiv.org/abs/2201.11903 "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"
[self-consistency]: https://arxiv.org/abs/2203.11171 "Self-Consistency Improves Chain of Thought Reasoning in Language Models"
[react]: https://arxiv.org/abs/2210.03629 "ReAct: Synergizing Reasoning and Acting in Language Models"
[tot]: https://arxiv.org/abs/2305.10601 "Tree of Thoughts: Deliberate Problem Solving with Large Language Models"
[reflexion]: https://arxiv.org/abs/2303.11366 "Reflexion: Language Agents with Verbal Reinforcement Learning"
[rag]: https://arxiv.org/abs/2005.11401 "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"
[lost-in-the-middle]: https://arxiv.org/abs/2307.03172 "Lost in the Middle: How Language Models Use Long Contexts"
[gorilla]: https://arxiv.org/abs/2305.15334 "Gorilla: Large Language Model Connected with Massive APIs"
[pal]: https://arxiv.org/abs/2211.10435 "Program-Aided Language Models"
[attention]: https://arxiv.org/abs/1706.03762 "Attention Is All You Need"
[bert]: https://arxiv.org/abs/1810.04805 "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding"
[gpt3]: https://arxiv.org/abs/2005.14165 "Language Models are Few-Shot Learners"
[chinchilla]: https://arxiv.org/abs/2203.15556 "Training Compute-Optimal Large Language Models"
[instructgpt]: https://arxiv.org/abs/2203.02155 "Training Language Models to Follow Instructions with Human Feedback"
[dpo]: https://arxiv.org/abs/2305.18290 "Direct Preference Optimization: Your Language Model is Secretly a Reward Model"
[constitutional-ai]: https://arxiv.org/abs/2212.08073 "Constitutional AI: Harmlessness from AI Feedback"
[deepseek-r1]: https://arxiv.org/abs/2501.12948 "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
[kimi-k2]: https://arxiv.org/abs/2507.20534 "Kimi K2: Open Agentic Intelligence"
[coala]: https://arxiv.org/abs/2309.02427 "Cognitive Architectures for Language Agents"
[swe-agent]: https://arxiv.org/abs/2405.15793 "SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering"
[openhands]: https://arxiv.org/abs/2407.16741 "OpenHands: An Open Platform for AI Software Developers as Generalist Agents"
[gen-agents]: https://arxiv.org/abs/2304.03442 "Generative Agents: Interactive Simulacra of Human Behavior"
[memgpt]: https://arxiv.org/abs/2310.08560 "MemGPT: Towards LLMs as Operating Systems"
[voyager]: https://arxiv.org/abs/2305.16291 "Voyager: An Open-Ended Embodied Agent with Large Language Models"
[mast]: https://arxiv.org/abs/2503.13657 "Why Do Multi-Agent LLM Systems Fail?"
[agentless]: https://arxiv.org/abs/2407.01489 "Agentless: Demystifying LLM-based Software Engineering Agents"
[openai-governance]: https://openai.com/index/practices-for-governing-agentic-ai-systems/ "Practices for Governing Agentic AI Systems"
[anthropic-trustworthy]: https://www.anthropic.com/research/trustworthy-agents "Trustworthy Agents in Practice"
[anthropic-rsp]: https://www.anthropic.com/responsible-scaling-policy "Responsible Scaling Policy"
[model-spec]: https://model-spec.openai.com/ "Model Spec"
[nist-ai-rmf]: https://www.nist.gov/itl/ai-risk-management-framework "AI Risk Management Framework"
[eu-ai-act]: https://eur-lex.europa.eu/eli/reg/2024/1689/oj "Regulation (EU) 2024/1689"
[lethal-trifecta]: https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/ "The lethal trifecta for AI agents"
[prompt-injection-patterns]: https://arxiv.org/abs/2506.08837 "Design Patterns for Securing LLM Agents against Prompt Injections"
[camel-prompt-injection]: https://arxiv.org/abs/2503.18813 "Defeating Prompt Injections by Design"
[agentdojo]: https://arxiv.org/abs/2406.13352 "AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents"
[owasp-llm-top-10]: https://genai.owasp.org/llm-top-10/ "OWASP Top 10 for LLM Applications"
[mcp]: https://modelcontextprotocol.io/specification "Model Context Protocol Specification"
[a2a]: https://a2a-protocol.org "Agent2Agent Protocol"
[agents-md]: https://agents.md/ "AGENTS.md"
[agent-skills]: https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills "Equipping agents for the real world with Agent Skills"
[skills-spec]: https://agentskills.io/specification "Agent Skills Specification"
[willison-skills]: https://simonwillison.net/2025/Oct/16/claude-skills/ "Claude Skills are awesome, maybe a bigger deal than MCP"
[acp]: https://agentclientprotocol.com/ "Agent Client Protocol"
[skills-creation]: https://agentskills.io/skill-creation/best-practices "Best practices for skill creators"
[anthropic-skill-authoring]: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices "Skill authoring best practices"
[claude-code-docs]: https://code.claude.com/docs/en/overview "Claude Code documentation"
[system-prompts-leaks]: https://github.com/asgeirtj/system_prompts_leaks "system_prompts_leaks"
[codex-docs]: https://developers.openai.com/codex "Codex documentation"
[anthropic-prompting]: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview "Prompt engineering overview"
[openai-prompting]: https://platform.openai.com/docs/guides/prompt-engineering "Prompt engineering"
[huyen-ai]: https://www.oreilly.com/library/view/ai-engineering/9781098166298/ "AI Engineering"
[aima]: https://aima.cs.berkeley.edu/ "Artificial Intelligence: A Modern Approach"
[ai-snake-oil]: https://www.aisnakeoil.com/ "AI Snake Oil"
[cs329z]: https://cs329z.stanford.edu/ "Engineering AI Agents"
[berkeley-mooc]: https://llmagents-learning.org/f24 "Large Language Model Agents"
[cc-by-4.0]: https://creativecommons.org/licenses/by/4.0/ "CC BY 4.0"

## License

Copyright © 2026 [edsvo][edsvo]. Licensed under [CC BY 4.0][cc-by-4.0].
