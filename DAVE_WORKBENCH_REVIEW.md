# Dave Workbench Review

This branch is an isolated review branch for Dave's Raven Workbench contribution.

## Review status

- Source archive reviewed for path traversal entries; none found.
- Bundled Windows-only Python runtime excluded from the review package.
- Windows launcher excluded; the source and documentation are retained.
- Backend test suite: 81 passed in the review environment.
- No live NetSuite or Shopify credentials are included in the review package.
- This is a review/demo workbench, not a production deployment.

## Source package

Upload the sanitized `Raven-Dave-Workbench-Source-Only.zip` from the ChatGPT conversation into the Codespace workspace, then extract it into `dave-review/`. Keep this review copy isolated from the existing Raven application until the review is complete.

## Important Codespaces note

The supplied local demo server binds to `127.0.0.1` and validates loopback Host/Origin headers. It is intentionally loopback-only and will not work unchanged through a forwarded Codespaces port. Do not make its port public. Before forwarding, implement a Codespaces-specific access control and host/origin policy, or use a private local tunnel.

The source declares Python `>=3.14,<3.15` in `backend/pyproject.toml`; the supplied tests also passed under Python 3.13.5 in the review environment, but the declared runtime requirement should be reconciled before standardizing the Codespaces setup.
