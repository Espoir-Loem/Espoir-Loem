<picture><source media="(prefers-color-scheme: dark)" srcset="readme/banner-dark.svg"><img alt="Espoir Loemba, product designer and software engineer. Creator of Nexy." src="readme/banner-light.svg" width="100%"></picture>

I design and build developer tools, from the architecture to the interface. I created **[Nexy](https://github.com/NexyPy/nexy)**, a Python full-stack framework, and I am building a programming language, a Python compiler and runtime, and a neuro-symbolic AI. Each project below links to its code, its releases and its CI.

<a href="https://nexypy.github.io/nexy/"><picture><source media="(prefers-color-scheme: dark)" srcset="readme/btn-docs-dark.svg"><img alt="Nexy documentation" src="readme/btn-docs-light.svg"></picture></a> <a href="https://github.com/NexyPy"><picture><source media="(prefers-color-scheme: dark)" srcset="readme/btn-github-dark.svg"><img alt="NexyPy on GitHub" src="readme/btn-github-light.svg"></picture></a>

&nbsp;

<picture><source media="(prefers-color-scheme: dark)" srcset="readme/head-projects-dark.svg"><img alt="Projects. What I maintain, with the facts you can check. GitHub and PyPI data, 3 December 2026." src="readme/head-projects-light.svg" width="100%"></picture>

**[Nexy](https://github.com/NexyPy/nexy)**: Next.js, in Python. File routes, layouts and islands, with FastAPI and Vite in one process: no second server and no CORS setup.

- **License and runtime:** MIT, Python 3.12+.
- **Releases:** v2.15.1 on 2 December 2026. 22 GitHub releases and 185 versions on PyPI since December 2024, with a `CHANGELOG.md`.
- **Contributors:** 7 outside contributors besides me.
- **Supply chain in CI:** CodeQL, OpenSSF Scorecard, a Socket dependency firewall and Dependabot, plus a `SECURITY.md` policy. The repository also holds an automated supply-chain audit (October 2026, covering v2.1.1).
- **Documentation:** 12 languages, `ARCHITECTURE.md`, `QUALITY_PLAN.md` and an `llms.txt` for coding agents.
- **Adoption:** about 37,000 PyPI downloads over the last six months, mirrors included (about 5,600 without mirrors), per [pypistats](https://pypistats.org/packages/nexy).

&nbsp;

**[Rune](https://github.com/runes-dev/rune)**: a Python compiler and runtime in Rust. It compiles `.py` ahead of time through LLVM, caches the native binary and rebuilds only what changed. Anything outside the supported subset runs on the Python interpreter.

- **Status:** early. v0.3.0 on 3 December 2026, MIT. The compiled subset is small today and the README says so.
- **Distribution:** installers for Linux x86_64, macOS (x86_64 and arm64) and Windows x86_64, with SHA-256 checksums verified before extraction.
- **Measurements:** benchmarks are published with the machine and toolchain that produced them (`benchmarks/`).
- **CI:** build, test and install-check workflows.

&nbsp;

**[Yidika](https://github.com/yidika-lab/yidika)**: a statically typed language you can run straight away or compile to native code. Written in Rust.

- **Status:** v0.4.0 on 17 November 2026, MIT. Started in September 2023.
- **Tooling:** a package registry, a lockfile (`yidi sync` installs exactly what `yidi.lock` records) and `yidi publish` for releases.
- **Quality:** benchmarks (`benches/`, `benchmarks/`), tests, a changelog, a security policy and CI.

&nbsp;

**[Axiome](https://github.com/Espoir-Loem/axiome)**: a deterministic, frugal and verifiable neuro-symbolic AI, built from scratch with no pretrained model.

- **Status:** early, Apache-2.0, no release yet.
- **Method:** design decisions are written as RFCs and ADRs before the code and merged through pull requests.
- **Quality:** an evaluation suite (`evals/`), tests and CI.

&nbsp;

<picture><source media="(prefers-color-scheme: dark)" srcset="readme/head-try-dark.svg"><img alt="Try it" src="readme/head-try-light.svg" width="100%"></picture>

```bash
uvx nexy new my-app
cd my-app
uv run nexy dev
```

```bash
curl -fsSL https://runes-dev.github.io/rune/install.sh | sh
rune main.py
```

```bash
curl -fsSL https://raw.githubusercontent.com/yidika-lab/yidika/main/install.sh | sh
yidi fib.yk
```

&nbsp;

<a href="https://www.linkedin.com/in/espoir-loemba">LinkedIn</a> · <a href="https://nexypy.github.io/nexy/">Nexy documentation</a> · <a href="https://github.com/NexyPy">NexyPy</a> · <a href="https://github.com/Luilka">Luilka</a>
