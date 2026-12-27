# AGENTS.md; ap-kit

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: Accounts payable: supplier bills, input-VAT recoverability (Article 168), and the three-way split between gross payable, deductible tax and expense. The line net is authoritative data, not a derivation; AP receives documents, it does not issue them. Recoverability never changes what is owed to the supplier. Published 2026-10-06 with a double-entry ledger suite posting the original-then-reversal pair for a supplier credit note.

| Registry | |
|---|---|
| area | money |
| status | core |
| crates.io | `ap-kit` |
| site | https://ap-kit.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->


## Where the truth lives

| Concern | File |
|---|---|
| Changelog | `CHANGELOG.md` |
| Crate manifest | `Cargo.toml` |
| Dependency audit config | `deny.toml` |
| Pattern adoption | `PATTERN_ADOPTION.md` |
| Supply chain audits | `supply-chain/` |
| Test suites | `tests/` |
