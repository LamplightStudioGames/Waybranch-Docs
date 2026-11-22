# Validation Results (v1.0.0)

This page records the verified clean-import, compliance, and automated smoke test results for **Waybranch 1.0.0**, published by **Lamplight Studio** (`FERNANDO SILVA DA LUZ LTDA`).

## Release Artifacts

| Package | Version | Shipped Files | Package Size | Content Aggregate SHA-256 | Package SHA-256 |
|---|---|---:|---:|---|---|
| `Waybranch-1.0.0.unitypackage` (Base) | `1.0.0` | `1323` | `17,122,013` bytes | `f8d711e94eb794cb322763a7a03bc8bd79f541ea1d5073fab742573c6c58c2b8` | `71c1a48fefa6244a6e211bc720ab7d84324cffec900d13fe0953b60cab45050f` |
| `Waybranch-OptionalDemos-1.0.0.unitypackage` (Optional) | `1.0.0` | `891` | `34,038,828` bytes | `c5e41773ada500655e88e8452cb2a566dfdc7a2adb41d3ef5ebc4ef50074be97` | `fa979278fb5a68ad22051480c0016bbefed62b8646371e8e15e066ca872a87f1` |

## Clean-Project Buyer Import & Smoke Matrix

Both `.unitypackage` archives were imported into empty Unity projects (with only standard Unity Registry packages) and verified for zero C# compiler errors, zero compiler warnings, zero unhandled exceptions, and passing shipped EditMode smoke tests (`DeterministicRandomTests`, `StableIdAndImmutabilityTests`, `MapValidatorTests`, `MapExplorationTests`, `MapHostAndContentRoutingTests`):

| Unity Version | Render Pipeline | Base Import (`CS err/warn/exc`) | Optional Import (`CS err/warn/exc`) | Core Smoke Suite | Result |
|---|---|---|---|---|---|
| `6000.3.25f1` | Built-in | `0 / 0 / 0` | `0 / 0 / 0` | `63 / 63` passed (`0` failed) | **Pass** |
| `6000.3.25f1` | URP `17.3.0` | `0 / 0 / 0` | `0 / 0 / 0` | `63 / 63` passed (`0` failed) | **Pass** |
| `6000.6.7f1` | Built-in | `0 / 0 / 0` | `0 / 0 / 0` | `63 / 63` passed (`0` failed) | **Pass** |
| `6000.6.7f1` | URP `17.6.0` | `0 / 0 / 0` | `0 / 0 / 0` | `63 / 63` passed (`0` failed) | **Pass** |

## Release Compliance & Quality Gates

- **Base Release Audit**: `exportEligible: true` (`1323` files scanned, `0` errors, `0` warnings, `0` private GUIDs, `0` unresolved URL placeholders).
- **Optional Demos Release Audit**: `exportEligible: true` (`891` files scanned, `0` errors, `13` path-length info advisories <= 126 chars, `0` private GUIDs).
- **Required Unity Package**: `com.unity.ugui` (`2.0.0`, includes TextMeshPro). No third-party Asset Store dependencies, no precompiled DLLs, no runtime AI calls, and no telemetry.
- **Support & Issue Tracker**: [Waybranch-Docs Issues](https://github.com/LamplightStudioGames/Waybranch-Docs/issues)
