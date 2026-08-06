# Marketing Skills

Cybr's private fork of [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills). It holds agent skills for marketing work, such as conversion optimization, copywriting, SEO, ads, and analytics.

## Layout

Each skill lives in its own folder under `skills/`:

```
skills/<skill-name>/
├── SKILL.md      # Required. Frontmatter (name, description) plus the instructions.
├── references/   # Optional. Longer docs the agent reads when it needs them.
├── assets/       # Optional. Templates and data files.
└── evals/        # Optional. Test cases for the skill.
```

`tools/` holds the tool registry: `tools/REGISTRY.md` lists the tools, `tools/integrations/` explains each API, and `tools/clis/` has small Node scripts that call them.

## Validation

Two scripts check that every skill is valid. Run them from the repo root:

```bash
./validate-skills.sh            # Checks frontmatter, names, and file size.
./validate-skills-official.sh   # Same check with the official skills-ref library.
```

## License

[MIT](LICENSE).
