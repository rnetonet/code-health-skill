# Code Health

An Agent Skill for reviewing and refactoring code with the practices in the Google Testing Blog's Code Health series. The [skill](skills/code-health/SKILL.md) gives agents a short workflow and links to practical guidance from all 31 posts, with attribution to each original article. [Google Testing Blog series](https://testing.googleblog.com/search/label/Code%20Health)

## Install globally for Codex and Claude Code

Install from GitHub from any directory and verify the installation.

```sh
npx skills add rnetonet/code-health-skill --skill code-health --agent codex claude-code --global
npx skills list --global --agent codex claude-code
```

If you have a local checkout, run the install command from the repository root with `.` in place of `rnetonet/code-health-skill`. To preview the skills in the checkout, run `npx skills add . --list`.

CLI installs from a public GitHub repository can list the skill automatically on skills.sh through anonymous installation telemetry. [skills.sh FAQ](https://www.skills.sh/docs/faq)

## Example prompt

> Use `code-health` to review this diff. Focus on places where a maintainer could misread the control flow or misuse the API. Give actionable findings and mark optional suggestions.

## Install from npm

Once the package is published, run these commands from the project where you want to use the skill.

```sh
npm install -D skills code-health-agent-skill
npx skills experimental_sync --agent codex claude-code
```

The Skills CLI discovers `skills/code-health/` inside the npm dependency and syncs it into the project. [Skills CLI npm sync reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-experimental_sync)

## Publish to npm

From the repository root, preview the package contents, then sign in and publish.

```sh
npm pack --dry-run
npm login
npm publish --access public
npm view code-health-agent-skill version
```

Run `npm pack` to create a local `.tgz` archive. If the package name is already taken, choose a name you control in `package.json` and update the npm commands above. [npm publishing docs](https://docs.npmjs.com/cli/v11/commands/npm-publish/)
