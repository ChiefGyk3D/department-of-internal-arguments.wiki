> Generated from docs/home.md at 6d1b289. Edit the repository file, not the wiki.

# Department of Internal Arguments

The repository is my shared home for AI agent personas and the domain knowledge they load, written once and generated for Claude Code, GitHub Copilot, ChatGPT and local models. The name is because the best thing a second agent can do for the first one is disagree with it, and because I wanted somewhere for those arguments to live that was not a pile of prompts copied between repos.

Release 0.4.0. Apache-2.0.

## Read in this order

1. [What and why](What-and-why): why thirteen roles and thirty-one packs, not a dozen personas.
2. [Install](Install): project and user layouts, preview then apply, `--update`, and why you never symlink.
3. [Roles](Roles): the thirteen roles, how they are generated, and what a tier means.
4. [Packs](Packs): the thirty-one domain packs and when to name one.
5. [Policies](Policies): the four policies every generated agent carries.
6. [Writing a brief](Writing-a-brief): the brief template and the lead's checklist.
7. [Overlay and ownership](Overlay-and-ownership): the marker hash, the private overlay and file modes.
8. [Evals and measurements](Evals-and-measurements): the pilot, what is not measured, and the behavioral evals.
9. [Relationship to SAFO and GYST](Relationship-to-safo-and-gyst): hooks, CI and the validator's workflow checks.

## Privacy

Public repo, so the validator greps the whole tree, `docs/` included, for IP addresses, home paths, machine-specific tool names and port numbers, and fails on a hit. Examples use placeholders: `N0CALL`, `N0TST`, `FN31pr`, `host`, `http://localhost:11434`. Raw transcripts, caption files and exported social posts are gitignored and the validator rejects them if they show up. See [SECURITY.md](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/6d1b289553ec83e6a3c8ab87be14e69c5cdab1ed/SECURITY.md) for reporting.

## License

Apache-2.0, © ChiefGyk3D (see [LICENSE](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/6d1b289553ec83e6a3c8ab87be14e69c5cdab1ed/LICENSE) and [NOTICE](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/6d1b289553ec83e6a3c8ab87be14e69c5cdab1ed/NOTICE)). The starter this grew from was also mine and was MIT licensed; the whole of it is relicensed here.
