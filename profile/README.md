<div align="center">
<img src="https://raw.githubusercontent.com/elnovarix/.github/main/assets/elnovarix-org.png" width="112" alt="Elnovarix">
<h1>Elnovarix</h1>
<p>An experimental language with a self-compiling seed and native Windows and Linux x86-64 backends.</p>
<p><a href="https://github.com/elnovarix/elnovarix#readme">Get started</a> · <a href="https://github.com/elnovarix/elnovarix/blob/main/docs/specification/0.1.md">Language reference</a> · <a href="https://github.com/elnovarix/elnovarix/blob/main/docs/status.md">Roadmap</a></p>
</div>

Elnovarix makes it possible to follow a program from its first token to its machine instructions. The bootstrap starts from a hexadecimal listing. The seed then rebuilds itself three times and compares the results.

```el
fn main() {
  let answer = 6 * 7;
  if answer = 42 {
    put 79;
    put 75;
    put 10;
  }
  ret 0;
}
```

This program writes `OK`. Try the [quickstart](https://github.com/elnovarix/elnovarix#readme) or inspect the [annotated machine code](https://github.com/elnovarix/elnovarix/blob/main/bootstrap/instructions.txt).

## Projects

| Repository | What you will find |
|---|---|
| [elnovarix](https://github.com/elnovarix/elnovarix) | Compiler, runtime, specification and conformance tests |
| [examples](https://github.com/elnovarix/examples) | Programs with executable output checks |
| [vscode-elnovarix](https://github.com/elnovarix/vscode-elnovarix) | Language support for Visual Studio Code |
| [setup-elnovarix](https://github.com/elnovarix/setup-elnovarix) | Reproducible toolchain setup for Windows and Linux runners |
| [rfcs](https://github.com/elnovarix/rfcs) | Design proposals and alternatives |

The current development build targets trusted programs. The Windows package driver resolves local modules offline. The general standard library and a stable ABI are future work.

<details><summary>Planned ecosystem</summary>
<img src="https://raw.githubusercontent.com/elnovarix/.github/main/assets/ecosystem.svg" alt="Proposed Elnovarix ecosystem">
</details>

Read the [contribution guide](https://github.com/elnovarix/elnovarix/blob/main/CONTRIBUTING.md) and include a minimal program with any bug report. [Report vulnerabilities privately](https://github.com/elnovarix/elnovarix/security/advisories/new).
