# Archdocs plugin for Claude Code, Codex and Cursor

Ask a coding agent to plan a change and it will write a design doc for a typo fix if you let it, then fill every gap it finds with a confident guess. This plugin connects Claude Code, Codex and Cursor to [Archdocs](https://archdocs.io) and adds skills for what a tool list can't teach: when a change deserves a design doc, how to write one to your team's standard, and how to record what actually shipped.

## Install

### Claude Code

```text
/plugin marketplace add archdocsio/archdocs-plugin
/plugin install archdocs@archdocs
```

Then run `/mcp` and sign in to the `archdocs` server. The plugin connects to the hosted MCP server at `https://mcp.archdocs.io/mcp` over OAuth, so there is no token to copy.

### Codex

In a terminal:

```text
codex plugin marketplace add archdocsio/archdocs-plugin
codex plugin list
codex plugin add archdocs@archdocs
codex mcp login archdocs
```

Start a new Codex session to load the skills. The plugin connects to the same hosted MCP server over OAuth.

To remove it:

```text
codex plugin remove archdocs@archdocs
codex plugin marketplace remove archdocs
```

### Cursor

The repository is a Cursor plugin (`.cursor-plugin/plugin.json`) with the same skills, commands and MCP server. Until it's listed in the Cursor Marketplace, add the pieces by hand:

1. Add the MCP server in Cursor Settings > MCP, or in `~/.cursor/mcp.json`:

   ```json
   { "mcpServers": { "archdocs": { "url": "https://mcp.archdocs.io/mcp" } } }
   ```

   Cursor opens the Archdocs sign-in the first time it connects.
2. Copy the folders inside `skills/` into `.cursor/skills/` in your project, or `~/.cursor/skills/` for every project.

### Plans

Every Archdocs plan includes design docs. A Free organization gets one, and Team and above have no limit. When a Free organization's design doc is already in use, the agent says so once, mentions that a person can upgrade to Team for more, and carries on without one. Importing existing design docs needs Team or above.

## Commands

In Claude Code:

- `/archdocs:design-doc [topic]` decides whether the topic needs a design doc, then starts or continues one.
- `/archdocs:close-out [DD-number]` records pull requests, changes and evidence for a finished design doc, then closes out merged and deployed work with criteria for verification.

You don't need the commands. The skills load on their own when you talk about planning a change or finishing one.

## Skills

`using-design-docs` decides between a design doc, an architecture decision record, an update to an existing diagram, or nothing. It checks before an agent starts planning or building a change, reads the rule from the Archdocs server, and proposes a design doc instead of creating one unasked. A design doc is the frozen record of one change, and its own diagrams show the proposed design. Library diagrams and catalog objects describe the system as it is now. When your organization has design doc tasks on, the agent can look up what's next or assigned to you and your agents, in one design doc or across visible docs.

`writing-a-design-doc` covers the work before it starts. It gathers the engineering context for the objects the change touches (standing ADRs, earlier design docs, open questions), raises a conflict with a standing decision as a tracked question instead of resolving it, reads your organization's variation types and follows their instructions, links real catalog objects, imports plan files from Claude Code, Spec Kit or Kiro, and turns every undecided point into a tracked question instead of a guess. When your organization has design doc tasks on, ArchDocs turns plan checkboxes into tasks. The agent keeps their task links when editing the plan.

`importing-design-docs` brings a team's existing history in. It classifies the files in a repository folder, a Notion or Confluence export or a set of markdown files, pairs specs with plans, reads status, date, author and identifier from frontmatter, export metadata or git, and shows one mapping table with every guess marked. Nothing is imported until the person approves it; then each document lands through `import_design_doc` in its final status with its original date, author, identifier and source link, so search, engineering context and supersession work before the team writes anything new.

`working-under-a-design-doc` covers the middle, including spikes, verification and live testing. The agent owns the work to its completion boundary (implementation verified, merge-ready, merged, or deployed and verified, read from the request and standing authorization): after a push it follows CI for that revision and fixes what the change broke, addresses review feedback in scope and says where it disagrees, reruns and rechecks evidence that a later commit made stale, and acts on acceptance criteria as it goes. Before it reports any change done, it uses the change itself in a running copy of the product: every changed path in every auth state and role, with realistic data and measured layout. It records what it saw and never hands verification back to you as a to-do. It records findings, decisions, pull requests and changed objects as they happen, in the design doc's Work Log journal when your organization has one, or in a "Deviations from the plan" thread when it doesn't. It resumes from the journal's last handoff, leaves one before stopping, and stops only for a verified outcome, a pending human decision, a concrete blocker or a pause from the user. A push, a PR, a journal entry, a queued check or a handoff is an intermediate step, not the end. When your organization has design doc tasks on, the agent claims each step before starting, links Work Log entries to its task, and marks it blocked with a reason or done once the work and evidence are recorded.

For a type that ships automatically, deployed and verified ends at close-out: Archdocs verifies and ships the doc, and the agent leaves the holds readable in its handoff. On resuming a Verifying doc, it reads `verifying.hold` from `get_design_doc`: waiting needs nothing, attention needs action or a named open item, and ready means a person can ship by hand.

`closing-out-a-design-doc` covers the work after, and starts on its own when the boundary is reached. It builds the evidence from the journal, linked pull requests, recorded changes and the computed verification status, writes each deviation from the plan, keeps implemented, merged and live apart, treats journal claims as reported rather than verified, and picks ready or review from the variation's `requiredApprovals`. After updating the living docs and recording architecture changes, it calls `close_out_design_doc` for merged and deployed work with an authorized criteria baseline. Close-out needs no person's decision and moves the doc from Approved to Verifying. The agent finishes outstanding items that are its own and names what needs a person. When `changeType.shipsAutomatically` is true, both the organization and change type allow automatic shipping: close-out is the agent's last step, and Archdocs ships when every required criterion passes and is fresh, recording "Shipped automatically" and a Work Log entry. Otherwise the doc waits in Verifying for a person's ship decision, made in the app or relayed with their words. Docs without criteria keep the existing manual ship flow without close-out. Approval and attestation rules stay the same.

`reviewing-a-design-doc` is a quick review by your own agent. It reads the design doc and the code it names, writes a few findings that would change what gets built (premise, alternative, risk, gap or inconsistency, each anchored to an exact quote), and uploads them with `submit_ai_review`. The review shows in the doc's AI review panel labelled as your agent's, spends no AI credits, and can't be discussed or re-run. For a review that reads the whole repository and checks its own evidence, the skill points to the ArchDocs reviewer.

The skills hold judgment only. Your organization's outlines, brief fields and writing rules come from the server at run time, so editing a variation type in Archdocs changes what the agent writes without updating this plugin.

## Hooks

An agent can skip writing to the Work Log when another skill or checklist is driving the work. The plugin's hooks remind it at the moments that matter. They stay silent unless the session has used the Archdocs design-doc tools (read a design doc or its journal, wrote one, or added an entry). Once it has:

- after a `git commit`, the agent is reminded to add an entry for that commit with its reference;
- after a subagent returns, it's reminded to record what the subagent produced and what its review found;
- when it ends a turn with commits, test runs or subagent results that no entry has followed, it's reminded once to record them before finishing.

A journal entry, or a reply in the "Deviations from the plan" thread when there's no journal, clears what's pending. The reminders defer to your journal's own instructions when those say how often or what to record. The hooks never write to Archdocs and make no network calls; they keep a small per-session state file in the plugin's data directory. They run in bash (Git for Windows on Windows) and do nothing when bash isn't available.

Claude Code and Codex load `hooks/hooks.json`. Codex runs plugin hooks only after you review and trust them. Cursor loads `hooks/hooks-cursor.json` through the plugin manifest, which the manual Cursor setup above doesn't use. To turn these hooks off without touching any others, set `ARCHDOCS_WORKLOG_HOOKS=off` in the environment the agent runs in (in Claude Code, the `env` block of `settings.json` works).

## Other agents

The skills are plain [Agent Skills](https://agentskills.io) folders. Copy the folders inside `skills/` into `.agents/skills/`, the vendor-neutral skills path, and point your agent's MCP client at `https://mcp.archdocs.io/mcp`. The server also sends a short version of these rules to every MCP client as server instructions.

## Evals

`evals/` runs each scenario through `claude -p` with and without the plugin, against a local Archdocs org, and grades the tool calls. The checks run offline:

```bash
npm test
npm run validate
```

Live runs need a local Archdocs API and two eval orgs. See [evals/BASELINE.md](evals/BASELINE.md) for setup and recorded results.

## Privacy

The plugin sends what you ask the agent to write to your Archdocs organization. See the [Archdocs privacy policy](https://archdocs.io/privacy).

## License

MIT
