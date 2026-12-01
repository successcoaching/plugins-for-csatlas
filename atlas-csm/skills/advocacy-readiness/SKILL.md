---
name: advocacy-readiness
description: "Reference-ask readiness read (UC-17, R1 form), run for a reference, review or case-study request the CSM names by its message id, or when the CSM names an account: walks the value chain ladder over the account's records, answers Ready only when Business Impact (rung 7) carries a standing proof of executive quality (the sponsor's acknowledgement on record), otherwise Not yet naming the missing rung and what would confirm it, then drafts the ask citing the proof's record id, with To and cc empty and the one active executive sponsor on the CRM shown beside it as a Suggested line, so the CSM picks who receives it; in R1 no reply to the requester is drafted, and the page says so. Reads no value from free text. Sends nothing; the ask waits for the CSM."
version: "0.2.0"
metadata:
  author: "todd@successhacker.co"
  tags: "csm advocacy reference case-study readiness value-chain business-impact uc-17"
argument-hint: "[account name or slug] [--request <message id>]"
deployment_target: plugin
atlas_skill_id: atlas-csm/advocacy-readiness
---

Call the csatlas connector tool `cs_atlas_get_skill` with `{ "id": "atlas-csm/advocacy-readiness" }`.
Follow the returned instructions exactly as if they were this file, applying
them to the user's request and arguments as given.

A skill id names another skill: `atlas-<name>/<skill>` (such as
`atlas-csm/qbr-builder`), or `<plugin>/<skill>`, where `<plugin>` stands for a
full plugin name such as `atlas-csm` and means the plugin the instructions are
talking about. A skill id is not a file path; never fetch
it as a file. Wherever you show a skill id to the user or write it into a file,
and when you suggest or hand off to that skill, use the name this host gives the
skill (in Claude Code and Cowork, `/atlas-csm:qbr-builder`), keeping any
arguments written after the id. If this host has no skill by that id, name the
plugin the user needs to install.

When the instructions name a file of this skill, either as a path or as a
`skill://atlas-csm/advocacy-readiness/<path>` address, fetch it with `cs_atlas_get_skill_file` using
the same id, the `bundle` value returned by `cs_atlas_get_skill`, and that
path, and only when the path is listed in the returned manifest.

A path starting `{config}` is configuration: read it with `cs_atlas_get_config`
and write it with `cs_atlas_set_config` when the session offers them, and otherwise resolve and cache it as the skill's config-resolution reference describes for a session without those tools; the file under `{workspace}/config` is
only the cache the instructions describe. A path starting `{workspace}` is in the
user's CS workspace, except while the instructions create a new workspace in a
folder the user chose, where `{workspace}` is that folder. The
workspace is the folder holding a valid `.cs-workspace.yaml` marker (one with
`layout_version` and `suite: claude-for-atlas`): a `workspace=` argument, else
the working folder or a connected folder or one level below either (ask the user
if there is more than one), else the `path` in
`~/.claude/plugins/config/claude-for-atlas/workspace.yaml`. Read and write such a
file with your own file tools, or with the tools that reach the user's computer
when the workspace is there, never through csatlas and never outside that folder.
With no workspace, treat such a file as missing, and before writing one stop and
suggest `atlas-cs-ops/workspace-init`, unless the instructions say what to do
without one.
Any other file reference that is not in the manifest is an error.

If a csatlas tool is not available, tell the user to connect csatlas from the
plugin's Connectors tab. If csatlas reports that this skill is not included in
their plan, say so. If csatlas reports that this skill has been retired, tell
the user to update the plugin. If a file the instructions name is not in the
manifest, tell the user this skill has a content problem and should be
reported. If csatlas reports any other error, tell the user the skills service
is unavailable and to try again shortly. In every one of these cases, stop. Do not carry out the
workflow from memory.
