# skill-strategy-scoring

Result-type BUILD that scores a trading strategy on a six-dimension card and writes a production parquet + HTML dashboard.

```powershell
cd 开发产物
python scripts/test.py
python scripts/build.py
python scripts/validate_build.py
```

```python
from scripts.strategy_score import score_strategy, format_report
res = score_strategy({...metrics dict...})
print(format_report(res))
```

See `开发产物/references/quality_evidence.md` for counterexample / gradient / boundary test evidence.

## License and maintenance

This distribution is licensed under [GPL-3.0-only](LICENSE). See [NOTICE.md](NOTICE.md) for the original MIT terms and attribution. Third-party data remains subject to its source terms. [abgyjaguo](https://github.com/abgyjaguo) maintains the QuantSkills release.

Cursor, Claude Code, Codex, Hermes and OpenClaw share the root [SKILL.md](SKILL.md). Keep the package intact and follow the [loader instructions](agents/portable-loader.md) from the repository root.
