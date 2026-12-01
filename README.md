# AIDD Trainee Skill Marketplace

A Claude Code plugin marketplace where trainees share the skills they build in the course (lab 7.1).

## Use the marketplace

```bash
claude plugin marketplace add Zenika-Training/skill-marketplace-31-Nov-26
claude plugin install hello-skill@aidd-trainee-marketplace
```

Start a new session, then call the skill with the plugin name as a prefix: `/hello-skill:hello`.

Remove it with `claude plugin marketplace remove aidd-trainee-marketplace`.

## Share your skill

1. Copy `plugins/hello-skill` to `plugins/<your-plugin-name>`.
2. Rename the plugin in `plugins/<your-plugin-name>/.claude-plugin/plugin.json`.
3. Replace `skills/hello/` with your skill folder (`skills/<skill-name>/SKILL.md`).
4. Add an entry to `plugins` in `.claude-plugin/marketplace.json`. The `name` must match `plugin.json`:
   ```json
   {
     "name": "<your-plugin-name>",
     "source": "./plugins/<your-plugin-name>",
     "description": "One sentence: when should someone use it?"
   }
   ```
5. Validate: `claude plugin validate .`
6. Test locally: `claude plugin marketplace add ./` then `claude plugin install <your-plugin-name>@aidd-trainee-marketplace`, and call `/<your-plugin-name>:<skill-name>` in a new session.
7. Fork this repo (or push a branch if you were given write access) and open a pull request from a branch `share/<your-plugin-name>`. Include the use case and your test results.

## Rules

- Do not include secrets, customer data or employee data in a skill, its examples or its description.
- Only touch your own `plugins/<your-plugin-name>/` folder and your own entry in `marketplace.json`.
- Keep plugin names lowercase with hyphens.
