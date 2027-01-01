<div align="center">

<img src="https://raw.githubusercontent.com/GontuSujithReddy/GontuSujithReddy/2a154bd03f2eea288a454f511fb447fdafc498ec/assets/hero.svg" width="100%" alt="Gontu Sujith Reddy — animated developer studio with a floating 3D-style robot." />

<br/>

<img src="./assets/greetings.svg" width="100%" alt="Hello World! Welcome to my developer space — animated lettering and floating 3D cubes." />

**OpenTelemetry Collector contributor · Go · Observability**

[Collector contributions](#open-source) · [Projects](#selected-work) · [Toolkit](#toolkit) · [Activity](#github-activity)

</div>

I'm **Gontu Sujith Reddy**, an engineering undergraduate interested in how infrastructure behaves when something goes wrong. I contribute Go fixes and regression tests to the [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector) and build web applications.

<!-- ORGUNDO:begin -->
## Open Source Organizations

(contributor)

<p align="center">
  <img src="./assets/cncf-projects-3d.jpg" width="100%" alt="CNCF, the Cloud Native Computing Foundation, above its two featured projects: OpenTelemetry and Prometheus. All three logos are rendered in 3D." />
</p>

<p align="center">
  <a href="https://www.cncf.io/">CNCF</a> · <a href="https://opentelemetry.io/">OpenTelemetry</a> · <a href="https://prometheus.io/">Prometheus</a>
</p>
<!-- ORGUNDO:end -->

<a id="open-source"></a>

## 🔭 OpenTelemetry Collector

One of my first Collector fixes started with a question. **What happens if a message size fits in an integer in MiB, but overflows when converted to bytes?** I [reported the issue](https://github.com/open-telemetry/opentelemetry-collector/issues/16498) and changed the gRPC configuration check to reject oversized inputs before multiplying.

### Merged contributions

| Area | What changed | Pull request |
| --- | --- | --- |
| gRPC configuration | Checked the maximum safe message size before converting MiB to bytes. | [#16490](https://github.com/open-telemetry/opentelemetry-collector/pull/16490) |
| Schema generation | Fixed namespace matching so `collector-extra` no longer matches `collector` and added a regression test. | [#16509](https://github.com/open-telemetry/opentelemetry-collector/pull/16509) |
| Collector CLI | Verified with a test that `--set` trims surrounding whitespace and preserves spaces inside values. | [#16638](https://github.com/open-telemetry/opentelemetry-collector/pull/16638) |
| Release guide | Corrected the remote branch reference to `origin/main` and fixed the v0.166.0 release date. | [#16527](https://github.com/open-telemetry/opentelemetry-collector/pull/16527), [#16508](https://github.com/open-telemetry/opentelemetry-collector/pull/16508) |
| Documentation | Fixed links to the specification in the identity conflict warnings. | [#16497](https://github.com/open-telemetry/opentelemetry-collector/pull/16497) |

### Open Collector pull requests

- [#16781](https://github.com/open-telemetry/opentelemetry-collector/pull/16781) · Test how `otelcol --set` handles nulls, numbers, booleans, special characters, Unicode and emoji.
- [#16777](https://github.com/open-telemetry/opentelemetry-collector/pull/16777) · Check that `--set=key=a=b` preserves the full value `a=b`.
- [#16773](https://github.com/open-telemetry/opentelemetry-collector/pull/16773) · Guard against a panic when a Go interface holds a typed nil network address.
- [#16728](https://github.com/open-telemetry/opentelemetry-collector/pull/16728) · Sort client metadata keys so encoding produces a consistent order.

<details>
<summary>Closed without merging (2)</summary>

- [#16727](https://github.com/open-telemetry/opentelemetry-collector/pull/16727) · Proposed stopping repeated reloads when the configuration watch channel closes.
- [#16528](https://github.com/open-telemetry/opentelemetry-collector/pull/16528) · Clarified the beta and stable examples for `make push-tags`.

</details>

[All Collector PRs](https://github.com/open-telemetry/opentelemetry-collector/pulls?q=is%3Apr+author%3AGontuSujithReddy) · [Merged](https://github.com/open-telemetry/opentelemetry-collector/pulls?q=is%3Apr+author%3AGontuSujithReddy+is%3Amerged) · [Open](https://github.com/open-telemetry/opentelemetry-collector/pulls?q=is%3Apr+author%3AGontuSujithReddy+is%3Aopen)

<a id="toolkit"></a>

## 🧰 Skills & toolkit

<p align="center">
<img src="https://github.com/user-attachments/assets/fb25feee-7da7-426e-ade9-af0333f08174" width="100%" alt="3D skills banner. Top row: C, Go, MySQL and OpenTelemetry (OTel). Bottom row: Git, GitHub, Linux, Bash and VS Code." />
</p>

**Currently learning** · Go concurrency, Linux, networking and how telemetry moves through Collector pipelines.

<a id="selected-work"></a>

## 🚀 Selected work

<img src="./assets/projects.svg" width="100%" alt="ResourceBridge: a connecting bridge; StockSense: floating inventory blocks; TrafficGuard AI: an isometric road. Decorative project illustrations." />

<table>
<tr>
<td width="50%" valign="top">
<h3>01 / ResourceBridge</h3>
<p>A community platform connecting resource owners with people who need spaces, gadgets, learning materials, and other shared assets.</p>
<p><code>Community</code> <code>Resource sharing</code></p>
<a href="https://github.com/GontuSujithReddy/Codeathon"><b>Explore repository →</b></a>
</td>
<td width="50%" valign="top">
<h3>02 / StockSense</h3>
<p>Inventory management with transparent stock signals and practical workflows for keeping business operations organized.</p>
<p><code>Inventory</code> <code>Operations</code></p>
<a href="https://github.com/GontuSujithReddy/stocksense"><b>Explore repository →</b></a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3>03 / TrafficGuard AI</h3>
<p>An AI-powered traffic congestion prediction agent exploring technology for smarter mobility.</p>
<p><code>AI exploration</code> <code>Mobility</code></p>
<a href="https://github.com/GontuSujithReddy/TrafficGuard-AI"><b>Explore repository →</b></a>
</td>
<td width="50%" valign="top">
<h3>04 / OTel Integer Overflow</h3>
<p>Fixed an integer-overflow risk in the Collector's gRPC message-size validation by checking the maximum safe MiB value before converting it to bytes.</p>
<p><code>Go</code> <code>gRPC</code> <code>Integer Safety</code></p>
<a href="https://github.com/open-telemetry/opentelemetry-collector/pull/16490"><b>OTel PR #16490 →</b></a> · <a href="https://github.com/open-telemetry/opentelemetry-collector/issues/16498">Issue #16498</a>
</td>
</tr>
</table>

<a id="github-activity"></a>

## 📊 GitHub activity

<!-- grfaremove:begin -->
<a href="./assets/grafana-activity.svg"><img src="./assets/grafana-activity.svg" width="100%" alt="30 Nov to 27 Dec 2026. 37 contributions in 14 active days, peak 10. OpenTelemetry Collector totals on 28 Dec 2026 — 6 merged, 4 open, 2 closed without merging." /></a>
<!-- grfaremove:end -->

<a href="https://raw.githubusercontent.com/GontuSujithReddy/GontuSujithReddy/0f07c87f4aba439fbd075ed0bc4bc12665abe475/assets/contributions-3d.svg"><img src="https://raw.githubusercontent.com/GontuSujithReddy/GontuSujithReddy/0f07c87f4aba439fbd075ed0bc4bc12665abe475/assets/contributions-3d.svg" width="100%" alt="Animated 3D contribution calendar from 28 December 2025 to 27 December 2026. 156 contributions across 40 active days, with a peak of 16 contributions in one day. Collector PRs through 28 December 2026. Blue marks open PRs, orange marks closed PRs, and green marks merged PRs." /></a>

[Recent pull requests](https://github.com/pulls?q=is%3Apr+author%3AGontuSujithReddy+sort%3Aupdated-desc) · [Merged contributions](https://github.com/pulls?q=is%3Apr+author%3AGontuSujithReddy+is%3Amerged) · [Issues I’ve opened](https://github.com/issues?q=is%3Aissue+author%3AGontuSujithReddy)

---

<div align="center">

<img src="https://raw.githubusercontent.com/GontuSujithReddy/GontuSujithReddy/5ab593fdaa75b92d010d9d8cc7c812bae8dd0799/assets/footer.svg" width="100%" alt="BUILD. LEARN. EVOLVE. Floating 3D-style words and coding cubes. One commit closer to something extraordinary." />

[Repositories](https://github.com/GontuSujithReddy?tab=repositories) · [Pull requests](https://github.com/pulls?q=is%3Apr+author%3AGontuSujithReddy) · [ORCID](https://orcid.org/0009-0003-2506-3489)

<br/>

<img src="./assets/thank-you.svg" width="100%" alt="Thank You! Thanks for stopping by. Keep building. Animated lettering and floating 3D cubes." />

</div>
