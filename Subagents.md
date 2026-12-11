# Subagents

_Subagents are specialized assistants that Claude Code can delegate tasks to._
Think of them as focused helpers: each one runs in its own conversation context window, does its work, and returns a summary to the main thread.
The intermediate steps -- all the file reads, searches, and tool calls -- stay isolated and never clutter your main conversation.

Subagents spinn up a separate context window. The subagent's starting context includes:

1. A custom system prompt from your configuration file that defines the subagent's role and behavior
2. A task description written by the parent agent based on what you asked for

The subagent then works on its own. 
It reads files, runs searches, edits code -- whatever it needs to do.
When it's done, only a summary comes back to your main conversation. Claude Code saves the rest of the subagent's conversation in a separate transcript file.

This means your main context stays clean. You get the answer without all the noise of the journey it took to find it. 
The tradeoff is that your main conversation doesn't see how the subagent reached its conclusions.

## Built-in Subagents

- General purpose subagent -- for multi-step tasks that require both exploration and action
- Explore -- for fast searching and navigation of codebases
- Plan -- used during plan mode for research and analysis of your codebase before presenting a plan

## Description is one line without new lines.

When you send a message to the main context window agent, the name and description of every available subagent are included in the system prompt.
This is how the main agent decides which subagent to launch and when. If you want better control over when a subagent gets triggered automatically,
the name and description are what you should tweak.

The description also plays a second role. When the main agent launches a subagent, 
it writes an input prompt to kick off the task. It uses the description as guidance for writing that prompt. 
So the description doesn't just control when a subagent runs -- it shapes what the subagent is told to do.

## Defining an Output Format

## Limiting Tool Access

Not every subagent needs access to every tool. Think about what a subagent actually needs to do, 
and only give it the tools required for that job. This does two things: it prevents unintended side effects, 
and it makes each subagent's role clearer when you have several of them.

Here's how to think about tool access for common subagent types:

- Research / read-only subagent -- Only needs Glob, Grep, and Read. Cannot accidentally modify files.
- Code reviewer -- Needs Bash access to run git diff and see what changed, but still doesn't need Edit or Write.
- Styling / code modification agent -- This is where you give Edit and Write access, because the subagent's job is to actually change your code.

## Effective subagents share four characteristics:

1. **Specific descriptions** -- The description controls when the subagent is launched and what instructions it receives. Write it to steer both.
2. **Structured output** -- Define an output format in the system prompt so the subagent knows when it's done and returns information the main thread can use.
3. **Obstacle reporting** -- Include a section in the output format for workarounds, quirks, and problems so the main thread doesn't have to rediscover them.
4. **Limited tool access** -- Only give a subagent the tools it actually needs. Read-only for research, bash for reviewers, edit/write only for agents that should change code.


## When subagents shine

Subagents work best when the exploration is separate from the execution. 
If each step in a task depends on what the previous step discovered, you want that work in your main thread. 
But if you just need an answer and don't care about the journey, delegate it.

Subagents excel at tasks where:

You need a result, not a play-by-play of how it was found
The exploratory work would clutter your main thread's context
The task benefits from a fresh perspective or a custom system prompt
When subagents shine

Subagents work best when the exploration is separate from the execution. 
If each step in a task depends on what the previous step discovered, you want that work in your main thread. But if you just need an answer and don't care about the journey, delegate it.

- Research task
- Code Reviews
- Custom System Prompts

Claude Code's default system prompt emphasizes concise, code-focused responses. That works great for coding, but not for everything.
Here are two cases where a custom system prompt makes the subagent genuinely better than the main thread:

- Copywriting subagent -- Give it instructions about tone, audience, and style.
Claude Code's default prompt tends toward concise technical writing, 
which really isn't what you want for a landing page or email campaign.
A copywriting subagent can have completely different instructions about voice and structure.

- Styling subagent -- Tell it in its system prompt to read your design system files first,
so it knows your color variables, spacing conventions, and component patterns before it starts writing any CSS.


## When Subagents Hurt

Expert Claims

1. Subagents that claim expertise rarely help. 
Prompts like "you are a Python expert" or "you are a Kubernetes specialist" add no value because Claude already has that knowledge. 
There's nothing a so-called expert subagent can do that your main thread can't do directly.

2. Sequential Pipelines

Sequential subagent pipelines create problems. 
Consider a three-agent flow: one to reproduce a bug, one to debug it, and one to fix it. 
Pipelines work when tasks are truly independent. 
They fail when each step depends on discoveries from the previous step -- and bug fixing almost always does. 
Information gets lost in the handoff between agents.

3. Test Runners

Test runner subagents tend to hide information you need. When tests fail, you want the full output to diagnose issues. 
A subagent that returns "tests failed" forces you to create additional debug scripts to get details that would have been visible in direct output.
Testing has shown that the test runner pattern performed worst among all configurations.


## The Decision Rule

When you're deciding whether to use a subagent, ask yourself one question: does the intermediate work matter?

If the answer is no -- you just need the final result -- delegate it to a subagent. 
If the answer is yes -- you need to see and react to what's happening along the way -- keep it in your main thread.


## Use subagents for:

- Research and exploration
- Code reviews
- Tasks that need a custom system prompt

## Avoid subagents for:

- "Expert" personas that don't add real capability
- Multi-step pipelines where each step depends on the last
- Running tests where you need full output for debugging


## Subagents and skills

Custom subagents don't see/inherit by default custom created skills, appropriate skill should be added in subagent.md file via 
skills field like
_skills: accessiblity-audit, etc_
