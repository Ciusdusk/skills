# Skills

A personal collection of reusable agent skills built on the [Agent Skills specification](https://agentskills.io/specification), with Codex as the first validation environment.

## Repository layout

Skills are organized by broad purpose, with one independent directory per skill:

```text
skills/
└── <category>/
    └── <skill-name>/
        ├── SKILL.md
        ├── scripts/       (optional)
        ├── references/    (optional)
        └── assets/        (optional)
```

Use categories such as `development`, `research`, and `productivity` when they contain actual skills. Each skill has a unique name across the collection. Add resources only when the skill needs them.

## Use a skill

Select the required skill directory and install it using the target agent's supported installation method. This is the source repository, not an automatically discovered or synchronized skill installation. Check each skill's declared tools and prerequisites before use.

The repository has no shared runtime or package dependencies. A custom installer, automatic synchronization, and multi-agent compatibility guarantees are out of scope for the initial version.

## Development

- [Project configuration](docs/project.md)
- [Agent entry point](AGENTS.md)
- [Issue conventions](docs/agents/issue-tracker.md)
- [Development workflow](docs/agents/development-workflow.md)
- [Domain documentation](docs/agents/domain.md)
- [PR template](.github/pull_request_template.md)

Track work in the [Skills project in Linear](https://linear.app/xciusdusk/project/skills-b4d90ae29ff3).
