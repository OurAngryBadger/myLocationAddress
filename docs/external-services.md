# myLocationAddress: external dependency inventory

## Source and applicability

Small Kotlin/Android demonstration-style project based on bounded source size and simple Gradle setup. No verified live store listing. Not marked abandoned simply because the snapshot is old.

- `myLocationAddress`, branch `master`, commit `319196df0f6fa89a49cf7fedad8c05bd3ea7bd13` (2018-05-01 snapshot). Scoped files read: 5.

## Runtime integrations

| Service | Observed role and confidence | Source evidence |
|---|---|---|
| Google Maps SDK | Maps dependency and explicit map operations in Kotlin. No Places SDK evidenced by this check. | `app/build.gradle`, `AndroidManifest.xml`, `MapsActivity.kt` |
| Android Geocoder | Reverse geocoding through platform API, not a separately credentialed custom geocoding HTTP endpoint in the inspected scope. | `MapsActivity.kt` |

## Build and distribution

Legacy Android Gradle/Kotlin and Google Maven/JCenter-era build dependency resolution. No observed native CI workflow, store upload integration, signing account or provider billing. No build was attempted.

## Ownership and current state

An SDK declaration proves dependency, and a first-party call site proves source integration, not live availability, authorization, paid usage or a current rollout. Provider console identity and account/billing state were not inspected. No secrets, URL parameters, private identity or signed artifacts are reproduced here.
