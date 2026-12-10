# sf-fac-test-defs

Software Factory definitions (factory-as-code) for staging tests.

Connect it as a definitions source: repo `https://github.com/teddyaryono/sf-fac-test-defs`, branch `main`, path `.factory`.

```
.factory/
  schema.json              # editor schema (factory schema)
  agents/coder.yaml        # Agent, role coder, promptMode append, skills [python-style]
  skills/python-style.yaml # Skill
```

Marker: the coder prompt holds `ECHO: violet-kestrel` (the scripted model's `[agent-echo]` word) and asks the model to
add `FAC_MARKER.md` with the line `violet-kestrel-42` in every change.

Webhook test push (staging final test, 2026-12-10).
