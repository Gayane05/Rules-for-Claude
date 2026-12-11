# Skill - Knowledge Claude applies automatically whenever it's relevant.

_A skill is a folder with a SKILL.md inside it: a name, a description that triggers it, and the procedure itself._
Only the descriptions load into context until a skill is needed, so there's little cost to packaging every procedure you repeat.
PR review checklist doesn't need to be in context when you're debugging — it loads when you actually ask for a review.

For example When you ask Claude to review this PR, it matches your request against available skill descriptions and finds this one. Claude reads your request, 
compares it to all available skill descriptions, and activates the ones that match.

Skills load on demand when they match your request. It only loads in the name and description, so it doesn't fill up your entire context window. 
Skills work best for specialized knowledge that applies to specific tasks.

Drop a reference.md next to SKILL.md for detailed material, then link to it from SKILL.md. Claude reads it only when it needs that depth. Your main file stays short.

## Three places to put instructions and when which one to use.

1. Conventions that apply all the time, things like naming rules or where files go, belong in your CLAUDE.md file. 
2. Procedures and reference material tied to a particular kind of task belong in a skill.
3. A rule that Claude must not be able to skip belongs in a hook, not in either of the above. 
That's because CLAUDE.md and skills are both instructions that Claude follows, while a hook is code that actually runs. 
If skipping the rule isn't acceptable, don't leave it up to instruction-following.


Example
A verification skill removes that dependency. Here's the shape of it. You ask Claude to refactor something. 
When it finishes, the change matches the skill's description, so the skill fires on its own. From there it:

Runs the test suite.
Reads the diff.
Checks that no test was weakened just to make things pass.
Reports pass or fail, with the evidence attached.

## Skills can be personal and project level.
- Personal skills go in ~/.claude/skills and follow you across all projects.
- Project skills go in .claude/skills inside a repository and are shared with anyone who clones it.
On Windows, personal skills live in C:/Users/<your-user>/.claude/skills.

Skill Priority

If you clone a repository that has a skill with the same name as one of your personal skills, which one wins? There's a clear priority order:

- Enterprise — managed settings, highest priority
- Personal — your home directory (~/.claude/skills)
- Project — the .claude/skills directory inside a repository

This lets organizations enforce standards through enterprise skills while still allowing individual customization. 
If your company has an enterprise "code-review" skill and you create a personal "code-review" skill with the same name, 
the enterprise version takes precedence. Skills from installed plugins sit outside this order. 
They're namespaced as /plugin-name:skill-name, so a plugin skill and another skill with the same name both load.

To avoid conflicts, use descriptive names. Instead of just "review," use something like "frontend-review" or "backend-review."


## When to Use Skills

Skills work best for specialized knowledge that applies to specific tasks:

Code review standards your team follows
- Commit message formats you prefer
- Brand guidelines for your organization
- Documentation templates for specific types of docs
- Debugging checklists for particular frameworks

The rule of thumb is simple: if you find yourself explaining the same thing to Claude repeatedly, that's a skill waiting to be written.

## Skill Metadata fields

The agent skills open standard defines the core fields in the SKILL.md frontmatter, and Claude Code adds many of its own, such as model. In Claude Code, all fields are optional, and only description is recommended. These four are a good place to start (the frontmatter reference lists the rest - link:https://code.claude.com/docs/en/skills#frontmatter-reference):

- name (optional) — Identifies your skill. Defaults to the directory name. If you upload the skill to Claude.ai or the Claude API, it's required and limited to lowercase letters, numbers, and hyphens, up to 64 characters.
- description (recommended) — Tells Claude when to use the skill. If you upload the skill to Claude.ai or the Claude API, it's required and capped at 1,024 characters. This is the most important field because Claude uses it for matching.
  A good description answers two questions:
    -- What does the skill do?  
    -- When should Claude use it?
If your skill isn't triggering when you expect it to, try adding more keywords that match how you actually phrase your requests. The description is what Claude uses to decide whether a skill is relevant, so the language matters.
- allowed-tools (optional) — Pre-approves the listed tools, so Claude can use them without asking permission while the skill is active.
  Sometimes a skill relies on the same handful of tools every time it runs, and you don't want to approve each call by hand. + 
  The allowed-tools field pre-approves the tools you list, so Claude can use them without a permission prompt for the rest of the turn that invoked the skill. + 
  The grant clears when you send your next message. +
  If the skill's instructions lead Claude to edit or write a file, that goes through your normal permission settings like any other tool call. + 
  One caution: listing Bash on its own pre-approves shell commands in general, so reserve that for skills you trust, or narrow it to a pattern such as Bash(git status *). +
  If you omit allowed-tools entirely, nothing is pre-approved and Claude uses its normal permission model for every tool. To go the other way and take tools away while a skill is active, use a separate Claude Code frontmatter field, disallowed-tools, which removes the tools you list from the set Claude can use.
- model (optional) — Sets the Claude model for one turn, when you start a message with /skill-name. When Claude runs the skill on its own, the session keeps its model. Even when you type the name, the session can keep its model.
That can happen in plan mode, in auto mode, or when your organization or settings restrict models.

## Progressive Disclosure

link:https://academy.claude.com/courses/introduction-to-agent-skills/configuration-and-multi-file-skills#progressive-disclosure:~:text=Claude%20can%20use.-,Progressive%20Disclosure,-%EE%82%99

Keep essential instructions in SKILL.md and put detailed reference material in separate files that Claude reads only when needed.

The open standard suggests organizing your skill directory with:

- scripts/ — Executable code
  Scripts in your skill directory can run without loading their contents into context. +
  The script executes and only the output consumes tokens. The key instruction to include in your SKILL.md is to tell Claude to run the script, not read it. +
  This is particularly useful for:
    -- Environment validation
    -- Data transformations that need to be consistent
    -- Operations that are more reliable as tested code than generated code
- references/ — Additional documentation
- assets/ — Images, templates, or other data files

Then in SKILL.md, link to the supporting files with clear instructions about when to load them:



_A good rule of thumb: keep SKILL.md under 500 lines. If you're exceeding that, consider whether the content should be split into separate reference files._



- Project skills in .claude/skills are shared automatically through Git — anyone who clones the repo gets them
- Plugins let you distribute skills across repositories via marketplaces for broader community use
- Enterprise managed settings deploy skills organization-wide with the highest priority, ideal for mandatory standards and compliance
   Administrators can deploy skills organization-wide through managed settings. +
   Each skill goes in .claude/skills/ inside the managed settings directory on each machine, for example, /etc/claude-code/.claude/skills/ on Linux. +
   Enterprise skills take the highest priority: they override personal and project skills with the same name.
- Subagents don't see the skills you've already invoked. If they have the Skill tool, they can still find and invoke skills
- Built-in agents (like Explore and Plan) don't preload skills. Only custom subagents can list skills to load at startup, in their skills field
