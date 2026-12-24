# Changelog

## [0.1.7](https://github.com/l-nmch/provider-openfga/compare/v0.1.6...v0.1.7) (2026-12-24)


### Bug Fixes

* **deps:** update all non-major go dependencies ([0a37683](https://github.com/l-nmch/provider-openfga/commit/0a37683e433f65235c1d46e053dcd2c5708499b9))

## [0.1.6](https://github.com/l-nmch/provider-openfga/compare/v0.1.5...v0.1.6) (2026-11-27)


### Bug Fixes

* **deps:** update all non-major go dependencies ([6570d0f](https://github.com/l-nmch/provider-openfga/commit/6570d0f4a45f372581622a44332196466d800510))
* **deps:** update all non-major go dependencies ([575e3c6](https://github.com/l-nmch/provider-openfga/commit/575e3c688964be343ffdfdd3b31b6b52348fe26e))
* **deps:** update kubernetes patches to v0.37.3 ([d3a4ee5](https://github.com/l-nmch/provider-openfga/commit/d3a4ee58d4f6ff9e35e6d9b47090dc92f6c36d17))
* **deps:** update kubernetes patches to v0.37.3 ([b89edd1](https://github.com/l-nmch/provider-openfga/commit/b89edd1e16244f1cbed9a44b78ea9d5b8155c306))

## [0.1.5](https://github.com/l-nmch/provider-openfga/compare/v0.1.4...v0.1.5) (2026-11-24)


### Bug Fixes

* **deps:** update module sigs.k8s.io/controller-runtime to v0.25.3 ([d4d0d23](https://github.com/l-nmch/provider-openfga/commit/d4d0d23f2f4eabec498f68873a401b6f160cc9ec))
* **deps:** update module sigs.k8s.io/controller-runtime to v0.25.3 ([e14d52b](https://github.com/l-nmch/provider-openfga/commit/e14d52bddf5db6193c1ef85980eadc02b77d1261))

## [0.1.4](https://github.com/l-nmch/provider-openfga/compare/v0.1.3...v0.1.4) (2026-11-12)


### Bug Fixes

* **deps:** update module github.com/openfga/go-sdk to v0.8.4 ([9cbc115](https://github.com/l-nmch/provider-openfga/commit/9cbc115fc5fa47f14b912242f3ec81ac62907809))
* **deps:** update module github.com/openfga/go-sdk to v0.8.4 ([a4b3cf4](https://github.com/l-nmch/provider-openfga/commit/a4b3cf45dc64ef15579fb13e296a1fb151e679f7))

## [0.1.3](https://github.com/l-nmch/provider-openfga/compare/v0.1.2...v0.1.3) (2026-10-29)


### Bug Fixes

* **deps:** update all non-major go dependencies ([b73a253](https://github.com/l-nmch/provider-openfga/commit/b73a253ebd2b9c0c872c16eac7f2b2f0dd236091))
* **deps:** update all non-major go dependencies ([e702c50](https://github.com/l-nmch/provider-openfga/commit/e702c503f08f23c5f6c4100a52476726f864c960))
* **deps:** update kubernetes monorepo to v0.37.2 ([5a0c97c](https://github.com/l-nmch/provider-openfga/commit/5a0c97cb3bd8479ae5284abf98123739d92a1c44))
* **deps:** update kubernetes monorepo to v0.37.2 ([88fb891](https://github.com/l-nmch/provider-openfga/commit/88fb891b5c49b423b6e941dbf84398f712aaa201))

## 0.1.2

- Build with Go 1.26.10 and golang.org/x/net v0.60.0, which fix the Go
  standard library and HTTP/2 vulnerabilities reported by govulncheck.
- Raise the vulnerable dependencies of the terraform-provider-openfga binary
  (golang.org/x/net, golang.org/x/text, google.golang.org/grpc,
  go.opentelemetry.io/otel) when the image builds it.
- Update Upjet to v2.5.1, which fixes null and empty collections being treated
  as drift, and crossplane-runtime to the stable v2.4.3.

## 0.1.1

- Fix `AuthorizationModel` never creating the first model of a store: the
  image now builds terraform-provider-openfga from source with the patches of
  `hack/upstream` applied, instead of using the released binary.

## 0.1.0

First release. All three resources of terraform-provider-openfga v0.5.1
(`Store`, `AuthorizationModel`, `RelationshipTuple`), namespaced and
cluster-scoped, for Crossplane v2.

- `AuthorizationModel` takes the model in the OpenFGA DSL through `modelDsl`,
  in addition to the JSON the Terraform provider takes, and normalizes either
  one to the same canonical form.
- `Store` refuses to reconcile when its name changes, instead of deleting and
  recreating the store.
