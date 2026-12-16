# Changelog

## 0.1.0 (2026-12-16)

### Features
- Added brownfield adoption: new `import_from_ids` input (bool, default `false`). When `true`, this module's rules are IMPORTED from their existing Cato ids (read from the export) instead of created (Private Access sections live in the parent module). Requires Terraform >= 1.16.0.

## 0.0.4 (2026-12-15)

### Changes
- Added optional input `section_id_to_start_after` (reserved; not yet honored -- provider has no section_to_start_after_id for this family).

## 0.0.3 (2026-12-01)

### Changes
- Require the Cato provider `>= 2.0.1` (was `>= 2.0.0`).

## 0.0.2 (2026-11-24)

- Require the Cato provider `>= 2.0.0` (now GA on the Terraform Registry).
- README: replaced the early-access/beta provider notice with a GA notice.

## 0.0.1 (2026-11-04)

- Initial release: bulk management of Private Access rules from a catocli JSON export, name-keyed state addressing.
- `allow_empty_policy` safety guard — planning fails on a 0-rule JSON unless explicitly allowed, protecting against truncated or wrong-tenant exports.
- README documents two brownfield-import options: native Terraform `import` blocks (recommended) and the `catocli import pa_rules_to_tf` CLI alternative.
