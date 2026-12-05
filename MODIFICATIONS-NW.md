# Modifications (MicroG NW)

MicroG NW is a modified version of MicroG-RE (https://github.com/MorpheApp/MicroG-RE), which is a modified
version of microG GmsCore (https://github.com/microg/GmsCore). Licence: Apache-2.0 (see LICENSE and LICENSES).

Changes made for NW Patcher:
- `basePackageName` changed from `app.revanced` to `app.nw` (build.gradle), so the app id is
  `app.nw.android.gms` and all permissions, actions, authorities and account types use the `app.nw` prefix.
- Spoof metadata keys, backup rules, credential capability name and shared preference file name use `app.nw`.
- Patched apps with `app.nw.*` package names are recognised as modified Google apps
  (phenotype, GServices, GCM delivery and self-check code); the old `app.morphe.*` / `app.revanced.*` /
  `app.rvx.*` prefixes are still accepted.
- The in-app updater, settings link and issue templates point to NIGHTWALKEROFC/MicroG-NW.
- Visible name changed from MicroG RE to MicroG NW; README rewritten; Morphe-only release steps removed.
