# Changelog

## 1.0.3 (2026-12-28)

* [PLT-6085] Fix HIGH GHSA-xh24-9qpg-8w28 in github.com/go-openapi/swag/jsonutils and HIGH GHSA-hwp8-w8pv-xq8f in github.com/go-openapi/swag/yamlutils: bump both to v0.27.1 (and swag/conv and swag/typeutils, required by jsonutils), without upgrading capsule to a new minor

## 1.0.2 (2026-12-03)

* [PLT-5596] Fix HIGH CVE-2026-39821 (golang.org/x/net and Go stdlib): bump Go to 1.26.11, golang.org/x/net to v0.63.0, google.golang.org/grpc to v1.83.1 and golang.org/x/text to v0.44.0

## 1.0.1 (2026-11-10)

* [PLT-5268] Fix HIGH CVE-2026-4738 in zlib: no Dockerfile changes needed, rebuilding picks up zlib 1.4-r0, now published in the Alpine 3.22 stable repo, through the `apk upgrade` already present in the image

## 1.0.0 (2026-08-04)

* [PLT-4570] Capsule: actualizar paquete crypto de 0.51.0 a 0.52.0
* [PLT-4328] Upgrade de Capsule
* Capsule upstream version: 0.13.7

Based on projectcapsule/capsule v0.13.7 plus Stratio modifications.

## Previous development

### Branched to branch-0.7 (2026-02-06)

* [PLT-2590] Bump Capsule upstream version to v0.10.3
* [PLT-3777] Feature: Adaptate to Semantic Versioning

* Capsule upstream version: 0.10.3



### 0.1.1-0.3.0 (Built: July 27, 2022)

* [EOS-6302] Bump Capsule upstream version to v0.1.1

### v0.1.0-0.2.0 (Built: June 1, 2022)

* [EOS-6302] Bump Capsule upstream version to v0.1.0
* [EOS-6302] Change versioning type to upstreamVersion-stratioVersion

### Branched to branch-0.1 (2021-09-15)

* [EOS-5453] Solve anchore report vulnerabilities
* [EOS-5172] Capsule error 500 when has deployed with more than one replica
* Adapt to Stratio CICD flow
* Add system-user-group as exception of capsule-user-group
* Using v0.0.5 tag from upstream as base
