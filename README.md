# Generic Skills

![Generic Skills repository banner](assets/brand/banner.png)

A collection of 39 skills for coding agents, covering software development, code review, debugging, security, research and writing. A skill is a folder with a `SKILL.md` entrypoint plus the references and helper scripts it uses; agents such as Codex, Claude Code and OpenCode load it when a task matches its description.

This is the portable edition of [patstack](https://github.com/subculture-collective/patstack), with personal and organization-specific details removed.

## Install

Download the package from npm and copy the skill folders you want into your agent's skill directory, for example `~/.claude/skills/` for Claude Code or `~/.codex/skills/` for Codex:

```sh
npm pack @subcult/patstack
tar -xzf subcult-patstack-*.tgz
cp -R package/skills/fix-bugs ~/.claude/skills/
```

Or clone the repository, which has the same `skills/` folder:

```sh
git clone https://github.com/subculture-collective/generic-skills.git
```

[Subsets](https://github.com/subculture-collective/subsets) can install the package as its `patstack` pack with `subsets pack add patstack`.

Copy a whole folder so its references and scripts stay together, and check for an existing skill of the same name before replacing it. Start a new agent session afterwards so the client discovers the skill. How tools are invoked depends on the client.

Skills only give instructions. They do not grant an agent permission to publish, deploy, delete or change external services.

## Included skills

- [`bash-scripts`](skills/bash-scripts/SKILL.md)
- [`build-and-fix-auth`](skills/build-and-fix-auth/SKILL.md)
- [`build-and-fix-ci`](skills/build-and-fix-ci/SKILL.md)
- [`build-and-fix-observability`](skills/build-and-fix-observability/SKILL.md)
- [`build-apis`](skills/build-apis/SKILL.md)
- [`build-cli-tools`](skills/build-cli-tools/SKILL.md)
- [`build-mcp-servers`](skills/build-mcp-servers/SKILL.md)
- [`build-rag-pipelines`](skills/build-rag-pipelines/SKILL.md)
- [`control-browser-and-desktop`](skills/control-browser-and-desktop/SKILL.md)
- [`define-requirements`](skills/define-requirements/SKILL.md)
- [`design-architecture`](skills/design-architecture/SKILL.md)
- [`evaluate-llm-behavior`](skills/evaluate-llm-behavior/SKILL.md)
- [`fix-bugs`](skills/fix-bugs/SKILL.md)
- [`fix-mcp-connections`](skills/fix-mcp-connections/SKILL.md)
- [`golang`](skills/golang/SKILL.md)
- [`handoff-and-recall-work`](skills/handoff-and-recall-work/SKILL.md)
- [`improve-performance`](skills/improve-performance/SKILL.md)
- [`investigate-code`](skills/investigate-code/SKILL.md)
- [`manage-deployment-secrets`](skills/manage-deployment-secrets/SKILL.md)
- [`manage-git-and-prs`](skills/manage-git-and-prs/SKILL.md)
- [`manage-roadmaps-and-issues`](skills/manage-roadmaps-and-issues/SKILL.md)
- [`map-codebase`](skills/map-codebase/SKILL.md)
- [`plan-and-implement-changes`](skills/plan-and-implement-changes/SKILL.md)
- [`postgres`](skills/postgres/SKILL.md)
- [`privacy-controls`](skills/privacy-controls/SKILL.md)
- [`python-projects`](skills/python-projects/SKILL.md)
- [`react-and-nextjs`](skills/react-and-nextjs/SKILL.md)
- [`refactor-code`](skills/refactor-code/SKILL.md)
- [`review-code-changes`](skills/review-code-changes/SKILL.md)
- [`rust`](skills/rust/SKILL.md)
- [`style-web-ui`](skills/style-web-ui/SKILL.md)
- [`test-driven-development`](skills/test-driven-development/SKILL.md)
- [`threat-modeling`](skills/threat-modeling/SKILL.md)
- [`throwaway-prototype`](skills/throwaway-prototype/SKILL.md)
- [`typescript`](skills/typescript/SKILL.md)
- [`upgrade-major-versions`](skills/upgrade-major-versions/SKILL.md)
- [`verify-implementation`](skills/verify-implementation/SKILL.md)
- [`write-and-revise-nonfiction`](skills/write-and-revise-nonfiction/SKILL.md)
- [`write-plainly`](skills/write-plainly/SKILL.md)

## Validation

```sh
python3 -m pip install PyYAML==6.0.3
python3 scripts/validate.py
```

The validator checks each entrypoint's frontmatter and local links, that every skill has a license, that the skill list matches `provenance.json`, and that every file matches its reviewed SHA-256 hash in `provenance.json`. It does not run helper scripts or test skills in an agent.

## Releasing

Set the version in `package.json`, refresh its hash in `provenance.json`, merge, then tag the commit on `main` (`v0.1.0`) and push the tag. `.github/workflows/release.yml` validates it, publishes `@subcult/patstack` to npm through trusted publishing and creates the GitHub release.

## Contributing

Report bugs and request features in [GitHub issues](https://github.com/subculture-collective/generic-skills/issues). Open pull requests on GitHub against `main`; CI runs `scripts/validate.py` on every pull request.

The skills are exported from patstack by its `scripts/public-edition.py`, so a change made only here is overwritten by the next export. Fix a skill in patstack where you can. Any change here must update the file's hash in `provenance.json`, or validation fails. Keep skills free of host names, private paths and account names.

## License

Original packaging and original material without another grant are licensed under [GPL-3.0-or-later](LICENSE). Imported skills keep their MIT or Apache-2.0 grants: see each skill's own license file, the files in `notices/` and `provenance.json`. Bundled frontend data keeps its separate MIT notice.

Repository artwork: [assets/brand](assets/brand/README.md).
