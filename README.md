# Project Templates

A language-independent starter repository for personal projects. It includes common engineering conventions, not a runtime or application framework.

## Start a new project

Use this repository as a GitHub template. Once it is enabled as a template and published, create an independent repository:

```sh
gh repo create my-project --template Ciusdusk/project-templates --private --clone
```

Replace this README with the new project's purpose and usage, fill in [project configuration](docs/project.md), and create or select that project's own Linear project before starting issue-based work. Do not copy the template's Linear identity into a derived project. The template does not grant permissions to push, create pull requests, or merge.

## Included files

- [AGENTS.md](AGENTS.md): entry point for coding agents.
- [Project configuration](docs/project.md): replace the placeholders for each derived project.
- [Issue conventions](docs/agents/issue-tracker.md): common Linear workflow.
- [Development workflow](docs/agents/development-workflow.md): Git, verification, and review.
- [Domain docs](docs/agents/domain.md): shared terminology and architecture decisions.
- [PR template](.github/pull_request_template.md): standard PR sections.

## Template maintenance

Only when maintaining the actual `Ciusdusk/project-templates` source repository, use [P-LNR-5](https://linear.app/xciusdusk/project/project-templates-a7a3f9149396) in Linear Team LNR. Derived repositories have their own Linear project and must not use P-LNR-5.

This base has no language dependencies. Add a complete language-specific template only when a real project requires it.
