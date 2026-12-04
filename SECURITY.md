# Security

## Reporting a problem

Don't open a public GitHub issue for a security problem. Email support@successcoaching.co instead, with a subject line that starts with `[Security] plugins-for-csatlas`.

Include:

- what the problem is and what it could let someone do;
- the files and lines involved;
- the steps to reproduce it, if you have them.

We'll acknowledge your report within 5 business days and agree a disclosure timeline with you.

## What this repository holds

These plugins hold no skill instructions and no keys. The files here are:

- the marketplace file and each plugin's manifest;
- each plugin's connector entry, which names the CSAtlas connector address and nothing else;
- the skill stubs, which ask the connector for a skill's instructions;
- the hooks, which run as Python and bash scripts on your computer whenever Claude asks you a multiple-choice question and whenever you send a prompt.

Reports we want most: a hook that does more than it should, a stub or manifest that points somewhere other than CSAtlas, and anything that exposes a credential.

What your skills can reach depends on the connectors you authorize and the access those connectors have. Problems in the CSAtlas service itself go to the same address.
