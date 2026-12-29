# Coding with Generative AI

_Page maintainers: Ole Mussmann_ [@OleMussmann](https://github.com/OleMussmann)

## Coding Agents

Use coding agents instead of e.g. [ChatGPT](https://chatgpt.com/) or [claude.ai](https://claude.ai/) websites, unless you work with highly sensitive data (see [Recommendations](#recommendations)). An agent sees your actual code and can run tests to check its own work. The trade-off is that it can also act, which is why the safety section (below) exists.

> agent = model + harness

A **model** is, in this context, a Large Language Model (LLM) that predicts the next token (we can imagine it, simplified, as "words") of a stream of words. The **harness** is the tooling that gives the LLM eyes, hands, and tools. Examples would be [Claude Code](https://claude.com/product/claude-code), [OpenCode](https://opencode.ai/), or the [Pi harness](https://pi.dev). These programs can not only output text, they can call command line tools, run scripts, read the output, and iterate on their approach.

## Subscription vs Tokens

To get started with agentic coding, you need access to an LLM. These often run in the cloud (local models are possible, but out of scope here), and you either pay for a subscription with a certain amount of usage, or you pay per token ("word") of input/output. Subscriptions are cheaper, but tie you into a certain ecosystem. Pay-by-token is more expensive, but gives you a lot of flexibility on which models to use - some models are better in e.g. design, front-end work or agentic coding than others.

Some vendors forbid using their subscription with other harnesses (e.g. using a Claude subscription with OpenCode instead of Claude Code).

## Split Planning and Implementation

Think of an AI coding agent as a fast, well-meaning junior colleague who commands your terminal. It tries eagerly to please you, and now and then it (very) confidently does the wrong thing. Before starting any work, take some time to spar with your agent about the problem at hand _until you have a shared understanding_. Pay close attention to unspecified boundary conditions where an LLM would need to start guessing. Write that plan to file somewhere, and use it as a guide for the implementation. You can also ask the agent to point out gaps in its own plan, or which good practices apply to the task at hand. Review those answers as critically as you would review its code.

## Model Size

LLMs come in all shapes and sizes. Heavier, "smarter" models are more expensive than smaller ones. You can usually save a lot of money (and other resources) if you choose a model fitting for the job you want to get done. Smart, expensive models do the planning, smaller ones take over the implementation.

## Mistakes and Malice

For recommending best practices we should first have a rough idea about your risk profile. To simplify, we consider two data scenarios:

1. Working with mildly sensitive data. This could be API keys that you could rotate, if leaked accidentally. We take this as a baseline, even if you don't think you have any sensitive data in the project.
2. Working with very sensitive data. This would be personally identifiable information, or anything that touches GDPR.

Furthermore, we assume two tiers of threats, honest mistakes and prompt injection.

### Honest Mistakes

Agents could accidentally read files that contain secrets, even if instructed otherwise.

### Prompt Injection

LLMs have difficulties distinguishing input and output, as well as data from instructions. If the agent reads a web page (or GitHub issue, or a PDF file; anything external, really) that contains machine-readable, hidden, malicious instructions in the source code - e.g. exfiltrate GitHub access keys, Bitcoin wallets, etc. - the LLM might be inclined to follow those malicious instructions.
The three aspects that make this dangerous are:

- Access to sensitive data
- Exposure to untrusted content (web pages, issues, emails, files)
- A way to communicate externally

If one of those three is removed, it gets much safer.

## Countermeasures

### Human Oversight

Most harnesses will prompt you if they detect the LLM wants to execute destructive commands like `rm -rf`. Read those prompts _carefully_ and don't approve commands you do not understand. Never use "skip all permissions" or "auto-approve" modes for convenience outside of a sandbox (see below).

### Git

Use git and commit before the agent starts. Read all changes as if they were a Pull Request from an external contributor (see [Bias and Output Verification](#bias-and-output-verification)).

### Instruction Files

Files like [AGENTS.md](https://agents.md/) and [CLAUDE.md](https://code.claude.com/docs/en/memory) can be used locally (a specific project) or globally (all projects on a specific machine) to give additional instructions to any new agentic coding session. Those can contain information on how to work with a certain code-base (e.g. how to run tests, which coding standards to adhere to, etc.), but also instructions _not_ to read files, like `.env` or other files that could contain secrets.

Treat those as strong suggestions. The agent reads them and usually follows them, but it can forget or misread them, and text it comes across elsewhere can talk it out of them.

### Harness Guardrails

Your harness settings can contain permission rules that [state which folders or websites an agent may access](https://arxiv.org/html/2606.15549). The software around the model enforces them, so they are more deterministic than the above instruction files. This protects against most honest mistakes, but will not hold back a determined compromised agent that would, for example, [write a script to read the file instead of accessing it itself](https://agentic-engineering.swmansion.com/becoming-productive/security/).

### Sandboxes

There are stricter ways to encapsulate agents called sandboxes. Some agents have one built in that you can switch on. These have various degrees of protection, but most try to allow-list internet access to only trusted pages that you need to supply, and try to prevent access to files outside the current working directory. They can be "in the way" quite a bit, depending on your workflow. Use them selectively until they mature further.

For full isolation, the sandbox could be a container or a virtual machine containing the code and the agent. Internet traffic would be filtered for malicious requests. All necessary secrets, like API keys, would be supplied as a placeholder and swapped out _outside_ the sandbox. This is rather complicated to set up correctly, and we don't have mature tooling yet to make this easy.

An overview of current sandboxing options can be found at [Kudelski Security: Sandboxing AI Coding Agents](https://kudelskisecurity.com/research/sandboxing-coding-agents).

### Recommendations

Use both Instruction Files and Harness Guardrails for your everyday work with no- or mildly-sensitive data. Those should be able to protect you against most mistakes that agents can make. Try using built-in sandboxes and see if the added protection is worth the more complicated way of working.

When working with highly sensitive data, _avoid_ agentic coding with direct access to that data. You can use LLMs to spar about architecture, or analyze pasted code snippets in, for example, the ChatGPT or claude.ai website. _Never paste real records, though, not even a few rows as an example_. You can also develop the code with synthetic data first, and then test it on the private data afterwards.

When you want an agent to work on a task autonomously, for example overnight, make sure to run in a sandbox or even better in full isolation.

Disclose your project's AI usage by adding an [AI declaration file](https://ai-declaration.org/).

## Bias and Output Verification

LLM output usually sounds very confident, but that does not mean it's correct or unbiased. The models are trained on biased real-world data, which can reinforce existing biases. Furthermore, if a model does not "know" the answer to a specific problem, it could make up something that sounds plausible. This is commonly called "hallucination" or, more precisely, "confabulation".

> Plausible is not the same as correct.

In the end, you are responsible for any LLM output that you use. Treat AI-generated code like any other external contribution: review it, test it, and make sure you understand it before you integrate it (see [Git](#git)). In research software, correctness and reproducibility depend on this. Only for throwaway work, such as a proof-of-concept, can you relax these checks.

## Copyright and Licenses

The legal frameworks are not fully developed yet, but the indications are that LLM generated code is not copyrightable in the EU and US. This means that any license you apply to LLM generated code will have nothing to enforce. Keep your personal efforts separate from LLM generations, e.g. with separate git commits. For a lawyer's perspective, see the FSFE webinar [Copyrightability of LLM-generated code](https://vc.ngi-0.eu/playback/presentation/2.3/12a3e70f84993d6c6f90efcc90fd77ce261fae24-1793274258194).

The code that the LLM creates _can_ be verbatim already licensed code. It is _your responsibility_ to not violate licenses of the original author. There is no mature tooling available yet that can reliably detect this. You can start with SCANOSS' (https://scanoss.com/) free public API (use via [scanoss.py](https://github.com/scanoss/scanoss.py)), but it has unspecified usage limits.

## Strengths and Weaknesses

Knowing which tasks suit coding agents and where they tend to fail saves time and keeps subtle defects out of research software.

### Well Suited

Coding agents work best as a sparring partner or pair programmer. Before writing code, talk through your design with the agent, ask it to flag edge cases, or compare alternative approaches, treating it like a quick junior colleague whose suggestions you still review critically. This also makes agents useful when you are learning a new technology: ask them to explain an unfamiliar library in terms of tools you already know, or walk through an existing module, and then verify key details against official documentation.

They are also strong at prototyping and exploring unfamiliar territory. You can scaffold a proof of concept or wire up a minimal example against a new API in minutes; if that prototype grows into production research software, treat it like any other draft and review, refactor, and test it properly.

For day-to-day maintenance, agents handle repetitive or mechanical work well, provided the acceptance criteria are clear. Writing boilerplate, migrating syntax across files, converting data formats, drafting initial test scaffolding, and building regular expressions are all reliable uses, as long as you check the result with tests and `git diff`. Expect the strongest results in mainstream languages and ecosystems with abundant public examples, such as Python, R (especially the tidyverse), SQL, and shell scripting. Agents are similarly effective at sifting through verbose build logs, CI output, and nested stack traces to narrow down a failure before you open a debugger.

### Dangerous Territory

Models have a limited effective attention span, even when they advertise large context windows. Feeding an entire repository or megabytes of logs into a single session degrades output quality. Keep tasks small and focused, pass only the files that matter, and start a fresh session when you move to a different problem.

Never use an agent as an oracle or run it on autopilot across multi-file changes without checkpoints. Confident phrasing is not evidence of correctness, and agents are prone to feature creep: they will happily introduce extra abstractions, add dependencies, or refactor unrelated files you did not ask them to touch. State clear boundaries up front (what to change and what to leave alone), inspect every diff, and revert unrequested edits before committing.

Be extra cautious in niche frameworks, specialist research libraries, or fast-moving APIs, where training data is sparse and models readily invent flags or mix incompatible versions. Supply the relevant documentation or local source code directly and verify everything in your actual environment.

Statistical, numerical, and scientific code deserves particular scrutiny. Agents regularly choose inappropriate statistical tests, coerce data types silently, drop missing (`NA` or `NaN`) values without warning, or introduce off-by-one and indexing-convention errors. Test analytical code against synthetic datasets with known ground truth and deliberate edge cases rather than trusting that output which _looks_ right actually _works correctly_ (see [Bias and Output Verification](#bias-and-output-verification)). Clean formatting, plausible docstrings, and passing smoke tests can easily hide subtle logic bugs or weak assertions, so read both the implementation and its tests carefully.

## Further Reading

- [Good practices for coding with AI](https://southampton-rsg-training.github.io/coding-with-ai/4-good-practices.html), an episode of the [Coding with AI](https://southampton-rsg-training.github.io/coding-with-ai/) lesson
- [RSE agent skills](https://github.com/fdiblen/rseng-agent-skills): instructions for agents on how to test, document, license, cite, package, release and review research software
- [EU Guidelines on Responsible Use of Generative AI in Research](https://research-and-innovation.ec.europa.eu/document/download/2b6cf7e5-36ac-41cb-aab5-0d32050143dc_en?filename=ec_rtd_ai-guidelines.pdf)
- [AI for Research: Governance and Infrastructure](https://doi.org/10.5281/zenodo.22076822)

### Talks

- [7 AI Terms You Need to Know](https://www.youtube.com/watch?v=VSFuqMh4hus), a short introduction to the vocabulary
- [AI and the future of RSEs/ng](https://www.youtube.com/watch?v=OTG2ZvS9yyQ) by Stephan Druskat
- [GenAI Training for RSEs](https://www.youtube.com/watch?v=TsCmD_LOYL8) by Toby Hodges
- [Beyond Hype and Panic: RSEs Navigating the Next Five AI-Driven Years](https://www.youtube.com/watch?v=FU1OMERjfOE) by Sandra Gesing

### AI Policies

If you maintain a project that accepts contributions, consider adding an AI policy that states how contributors may use AI tools. See the Scientific Python [community considerations around AI](https://blog.scientific-python.org/scientific-python/community-considerations-around-ai/), and the policies of [SciPy](https://scipy.github.io/devdocs/dev/conduct/ai_policy.html), [xarray](https://docs.xarray.dev/en/latest/contribute/ai-policy.html) and [DuckDB](https://github.com/duckdb/duckdb/blob/main/AI_POLICY.md) for examples.
