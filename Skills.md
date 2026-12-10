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


