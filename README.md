# Code Health

An Agent Skill for reviewing and refactoring code with the practices in the Google Testing Blog's Code Health series. The [skill](skills/code-health/SKILL.md) gives agents a short workflow and links to practical guidance from all 31 posts, with attribution to each original article. [Google Testing Blog series](https://testing.googleblog.com/search/label/Code%20Health)

## Try it locally

From this folder, list the skill or install it for your agent.

```sh
npx skills add . --list
npx skills add . --skill code-health
```

Example prompt

> Use `code-health` to review this diff. Focus on places where a maintainer could misread the control flow or misuse the API. Give actionable findings and mark optional suggestions.

## Share through skills.sh

Push this folder to a public GitHub repository. Replace `OWNER/REPO` with its GitHub path in the command you share.

```sh
npx skills add OWNER/REPO --skill code-health
```

Skills.sh ranks skills using CLI installation telemetry. [Skills.sh documentation](https://www.skills.sh/docs)

## Share through npm

The package ships `skills/code-health/` with its Markdown references. Check that you can publish the name in `package.json`, or set a name under your npm scope. From this folder, inspect the package and publish it when ready.

```sh
npm pack --dry-run
npm publish --access public
```

After publication, consumers can install the package and sync the skill into their agent. Use the published package name if you changed it.

```sh
npm install -D skills code-health-agent-skill
npx skills experimental_sync
```

The npm integration uses the Skills CLI's experimental sync command. [Skills CLI command reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-experimental_sync)
