# Workflow Runner

A Biorouter extension for workflow tools.

Retired. This extension no longer runs workflow tools and only reports that it is retired. Remove it.

Current version: **0.2.0**

> **Retired.** Workflow Runner was retired on 2026-11-22 and no longer calls any service. Why: It ran local commands without the secret guard. The Developer extension is the one command runner and carries the guard. Use instead: Use the Developer extension with the workflow-management skill.

This is the final release of a retired Biorouter extension. It replaces every
earlier tool with one, `workflowrunner_status`, which shows the notice above. It holds no
credentials, reads no setting and calls no service. Remove the extension in
Biorouter once you no longer need the notice.

## Tools

- `workflowrunner_status`: shows why Workflow Runner was retired and what to use instead. It calls no service.

## Bundled skills

Every skill an earlier release bundled is kept, and each now says where its content
moved. An update never deletes a file an earlier version installed, so keeping the
paths is what replaces the old instructions.

## Develop and release

```bash
uv sync
uv run python -m unittest discover -s tests -v
uv run python scripts/build_brxt.py
```

Do not edit `src/workflowrunneragent/_kit/` or `tests/kit_testing/`: they are vendored from the BRXT
adapter kit in the Biorouter repository (`scripts/brxt-adapter-kit/`).

## Provenance and credits

Made by the Baranzini Lab (Wanjun Gu, UCSF).

Original work of the Baranzini Lab.

Version 0.2.0 of `workflowrunneragent` reports that this extension is retired.

The extension and the Biorouter BRXT adapter kit 1.0.0 used for this release are licensed under Apache-2.0.

### Contributors

- Wanjun Gu, Baranzini Lab, UCSF: author

This extension's copyright line and licence are in `LICENSE` and `NOTICE`.

Curated and organized by Wanjun Gu, Baranzini Lab, UCSF.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
