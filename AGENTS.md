<!-- ontrack:begin -->
## Project instructions (ontrack)

When asked to review, rule on or supersede an ADR, run `npx ontrack review [adr]` and follow its output. When asked to record a new decision, run `npx ontrack decide` and follow its output.

### Langue de travail (demo/ADR-0001-langue)

```yaml
localization:
  language: french
```

- Write documentation, commit messages and comments in the language of localization.language.
- Restate each idea in that language; do not translate an English sentence word for word.

### Revue et fusion (demo/ADR-0002-revue)

```yaml
review:
  by: maintainer
  approvals: 1
```

### README (demo/ADR-0003-readme)

```yaml
docs:
  readme: required
```

<!-- ontrack:end -->
