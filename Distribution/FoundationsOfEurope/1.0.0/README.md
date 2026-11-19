# Foundations of Europe — Release 1.0.0

This directory contains the signed, downloadable release package for
**Foundations of Europe**, a 120-artifact collection covering European
cultures from the Neolithic through early antiquity.

## Release identity

- Collection ID: `collection-86B58610-6DCF-4CA6-AAFB-FFEEEBA02A6D`
- Release ID: `457A8B0C-D74D-43E2-BFCA-CEDC914211B4`
- Apple product ID: `com.lordenshire.relictrace.foundations.europe`
- Publisher key ID: `lordenshire-curated-publisher-2026`
- Image delivery: Offline
- Access: Separate purchase

The package and detached signature retain the verifier-required layout under
`CuratedReleases/`. Keep both the release directory and its matching file in
`Signatures/` together when distributing the release.

## Verification

Use the macOS publisher CLI before publishing or installing:

```bash
RelicTracePublisherCLI verify --release \
  /absolute/path/to/CuratedReleases/collection-86B58610-6DCF-4CA6-AAFB-FFEEEBA02A6D/457A8B0C-D74D-43E2-BFCA-CEDC914211B4

RelicTracePublisherCLI verify-signature --release \
  /absolute/path/to/CuratedReleases/collection-86B58610-6DCF-4CA6-AAFB-FFEEEBA02A6D/457A8B0C-D74D-43E2-BFCA-CEDC914211B4
```

GitHub is used for hosting and delivery. App Store Connect must separately
contain the matching non-consumable product ID, and the app must verify the
StoreKit entitlement before granting collection access. A signed package does
not grant gameplay access by itself.
