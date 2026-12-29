# Contributing to SHIRO CodeMind

Thanks for helping improve SHIRO. Contributions to source indexing, parser reliability, evidence quality, security, accessibility, and documentation are welcome.

## Before opening a pull request

1. Read the [README](README.md) and check the documented product boundaries.
2. For substantial changes, open an issue first to agree on the approach.
3. Keep each pull request focused and explain why the change is needed.
4. Never commit API keys, OAuth secrets, database credentials, local environment files, private source code, or personal information.

## Development setup

Use Python 3.10+ and Node.js 20+. Follow the local development instructions in the README.

Run the existing checks from the repository root:

```powershell
py -m unittest discover -s tests -v
py -m py_compile server.py api/index.py
node --check web/app.js
npm run build
```

If a change affects behavior, add or update tests. Report the exact commands run and their results in your pull request.

## Engineering principles

- Keep repository indexing read-only; never execute indexed source code.
- Treat imported repository content as untrusted input.
- Preserve commit provenance for indexed snapshots and generated artifacts.
- Validate file paths, line ranges, payloads, and external redirects.
- Keep provider credentials server-side and send only bounded, relevant excerpts to model providers.
- Document parser limitations and avoid implying that heuristic relationships are complete.
- Do not describe hosted deployment as production-ready unless its required external services and controls have been verified.

## Pull request checklist

- [ ] The change addresses one clear problem.
- [ ] Relevant tests and checks have been run.
- [ ] New behavior has tests or a reproducible manual verification procedure.
- [ ] Documentation and examples match the implementation.
- [ ] No secrets, private data, generated local files, or unrelated changes are included.
- [ ] Security and data-handling implications are documented.

Please include the problem, proposed change, verification performed, and any remaining limitations.
