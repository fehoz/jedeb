# jedeb design notes

These design notes explain why jedeb keeps its line audit report sorted, small and free of runtime dependencies.

Scope: line audit for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trailing double spaces create hard line breaks that editors often strip, so the parser treats that case explicitly.
