---
name: catalog-init
description: >
  Build a practice's first Outcome and Value Catalog when it has none, and
  ratify it when CS leadership has reviewed it. Gathers the product's
  capabilities from the company profile and the material the user points at,
  turns each into a catalog entry through atlas-rev-ops/outcome-statement-builder,
  assigns every entry a deliverability tier with its evidence, saves the
  registry to the workspace and records its path and status in the company
  profile. Use when the guided setup or a vbs or vfa skill says the practice has
  no catalog, when a catalog is provisional and leadership has signed it off
  (--ratify), or after a major release (--refresh). Distinct from
  /atlas-rev-ops:outcome-statement-builder, which crafts one batch of entries
  and is called by this skill; this skill owns the whole registry and the
  profile rows that point at it.
argument-hint: "[--ratify] [--refresh] [--from <paths or urls>] [workspace=<path>]"
version: "0.1.0"
deployment_target: plugin
config_skill: true
atlas_skill_id: atlas-cs-ops/catalog-init
---

Call the csatlas connector tool `cs_atlas_get_skill` with `{ "id": "atlas-cs-ops/catalog-init" }`.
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
`skill://atlas-cs-ops/catalog-init/<path>` address, fetch it with `cs_atlas_get_skill_file` using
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
