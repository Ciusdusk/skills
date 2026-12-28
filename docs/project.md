# Project configuration

- Project name: Skills
- Purpose: Design, maintain, and validate a personal collection of reusable skills conforming to the [Agent Skills specification](https://agentskills.io/specification), with Codex as the first target for verification.
- Linear team: LNR (Lunaris)
- Linear project: [Skills (P-LNR-6)](https://linear.app/xciusdusk/project/skills-b4d90ae29ff3)
- GitHub repository: [Ciusdusk/skills](https://github.com/Ciusdusk/skills)
- Default branch: main
- Runtime and tooling: No repository-wide language runtime, package manager, or application dependency. Git, GitHub, Linear, and Codex support the development workflow. Declare specific tools and runtimes in the individual skill when needed.
- Repository layout: `skills/<category>/<skill-name>/SKILL.md`; broad purpose categories, unique skill names, optional colocated scripts, references, and assets. Shared project documentation lives in `docs/`. Create directories only when they contain real content.
- Verification commands: Run `git diff --check` and `git diff --staged --check` for relevant changes. Review changed Markdown, relative links, examples, and scope. No common build, lint, test runner, or CI is configured. Run any declared skill-specific checks; record commands and results in the corresponding Linear issue.
- Project-specific constraints: Use existing agent-supported installation methods. Do not add a custom installer, automatic synchronization, a shared runtime, or platform adapters without a real requirement and an approved issue. Preserve the inherited development and approval workflow. Keep credentials and private content out of source and verification records.

## Skill verification

For each new or changed skill:

1. Check the required `SKILL.md` metadata, unique name, directory structure, and references against the Agent Skills specification.
2. Verify the intended task in Codex using a safe test case. Include relevant non-trigger, missing-input, failure, or permission-boundary scenarios. Use mocks or disposable fixtures for side-effecting actions; obtain explicit approval before any real external write.
3. Record the actual outcomes and any untested cases in Linear. Do not claim support for other agents without verification.

For documentation-only changes, verify documentation and configuration; behavior tests are required when skill behavior changes.
