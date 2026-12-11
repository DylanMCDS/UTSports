# Shared-file owners

One writer per shared file. Others ask the owner with `uak msg ID --kind request`. Patterns are relative, with no spaces; directories end in `/`.
An owner is not a prerequisite for everyone: consumers work on published contracts and mocks. To transfer ownership, open a PR to main.

| Pattern | Owner task |
|---|---|
| pyproject.toml | US-001 |
| uv.lock | US-001 |
| web/package.json | US-001 |
| web/package-lock.json | US-001 |
| app/main.py | US-001 |
| app/config.py | US-001 |
| Dockerfile | US-001 |
| render.yaml | US-001 |
| .env.example | US-001 |
| .github/workflows/ | US-001 |
| .uak/PROJECT.md | US-001 |
| app/schemas/ | US-002 |
| app/fixtures/ | US-002 |
| app/stages/contract.py | US-002 |
| app/services/store.py | US-002 |
| web/src/lib/types.ts | US-003 |
| web/src/lib/endpoints.ts | US-003 |
| web/src/lib/mocks/ | US-003 |
| web/DESIGN.md | US-004 |
| web/src/index.css | US-004 |
| web/src/App.tsx | US-004 |
| web/src/lib/ui/ | US-004 |
