# XELO Labs — XCA modernisation

Base: XCA 2.9.0. Preserve upstream copyright, licence, history, database compatibility and PKI operations. GitHub main remains unchanged until reviewed.

## Approved UI baseline XCA-UI-C-01
The user-selected reference is the LIGHT Windows-style certificate inventory, with a pale grey left sidebar, blue accent, top global search, central certificate table, lower tabbed details and certificate hierarchy, and right quick actions and certificate health panels. It is not the dark workstation concept. Preserve proportions, density and layout. No GitHub fork labels, badges, version suffixes or concept banners in product UI. Use authentic XELO Labs artwork only; source asset must be located and verified before branding. No generated substitute logo. Use consistent locally bundled licensed SVG icons (Lucide proposed), never emojis or Unicode pictograms as icons. Retain accessibility, keyboard navigation, scaling and contrast. Replace build promo panel with workspace/database information. Add CRL navigation. All screens and dialogs follow the same light design. Exact reference image still needs to be added to the repository.

## Phase 00
- Record exact base commit, compiler and dependency versions; inspect upstream workflow and build instructions.
- Reproduce original Qt 6 / MinGW / OpenSSL Windows build; use matching architecture and ABI. Existing CMake contains GNU flags; do not assume MSVC compatibility.
- Run CTest and existing tests; smoke-test new disposable database, key generation, CSR, CA issuance, renewal, revocation, CRL, export/import and opening a copied legacy database.
- Build portable ZIP and MSI using existing packaging; test clean Windows VM without development SDK.
- Inventory dependencies and licences; check known security issues; resolve critical findings before distribution.
- Never use production private keys or databases for testing.
- Record actual results and blockers; no fabricated passes.

## Phase 01
Implement light shell using existing Qt Widgets and UI models. Keep existing functionality reachable and existing signal/slot connections intact. Add resizable/collapsible panels and data-backed search, inventory, details and health. No fake production metrics. Verify actual logo and icon assets and retain licences. Test all screen sizes, high DPI and keyboard workflows. Do not change crypto or schema as part of the visual redesign.

## Subsequent phases
02 inventory and filtering; 03 CA and CSR workflows; 04 security and audit (critical fixes earlier); 05 diagnostics; 06 discovery; 07 CLI and automation; 08 integrations; 09 release.

## Delivery
Use feature branches and pull requests against main. Windows first; preserve cross-platform compatibility. Each phase requires build, tests and explicit acceptance before merge. No mandatory cloud connection. Never publish secrets or private keys. Branding, package identity and upstream attribution must be reviewed separately before release.
