<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/windgap-dev/windgap/main/docs/images/windgap-dark.svg">
    <img src="https://raw.githubusercontent.com/windgap-dev/windgap/main/docs/images/windgap.svg" alt="Windgap" width="340">
  </picture>
</p>

**Windgap is a fast, lightweight Kubernetes [Gateway API](https://gateway-api.sigs.k8s.io/) implementation, written in Rust, with a data plane built on [Pingora](https://github.com/cloudflare/pingora).**

A controller watches `Gateway`, `HTTPRoute` and the resources around them, and gives every Gateway its own proxies. Routes and certificates reach the proxies in milliseconds, with no reload and no dropped request.

| | |
|---|---|
| **Code, charts and documentation** | [windgap-dev/windgap](https://github.com/windgap-dev/windgap) |
| **Install** | [docs/install.md](https://github.com/windgap-dev/windgap/blob/main/docs/install.md) |
| **Releases** | [Releases](https://github.com/windgap-dev/windgap/releases) and the [changelog](https://github.com/windgap-dev/windgap/blob/main/CHANGELOG.md) |
| **Benchmark** | [Results against six other gateways](https://github.com/windgap-dev/windgap/blob/main/bench/RESULTS.md) |
| **Bugs and ideas** | [Issues](https://github.com/windgap-dev/windgap/issues) |
| **Security reports** | [Report a vulnerability privately](https://github.com/windgap-dev/windgap/security/advisories/new) |
| **Contributing** | [CONTRIBUTING.md](https://github.com/windgap-dev/windgap/blob/main/CONTRIBUTING.md) |

Windgap is open source under the [Apache License 2.0](https://github.com/windgap-dev/windgap/blob/main/LICENSE). It is built on Pingora and uses it as a library. It is not affiliated with Cloudflare.
