---
title: zopa
subtitle: Rego-shaped policy engine for proxy-wasm
labels:
  category: proxy
  layer: network
inventors:
- independent
code:
- https://github.com/dyokto/zopa
docs_features:
  envoy:
    note: |
      Runs as a proxy-wasm filter inside Envoy, so the decision is made in
      the proxy's VM rather than over ext_authz. Policies are written in
      Rego, converted from `opa parse --format json` output.
---

A ~75 KB WebAssembly module, written in Zig, that evaluates policies converted from Rego. Policies go through `opa parse` and a converter that refuses constructs it cannot express; the supported subset is listed in the README. One module serves every policy.
