# YINI-lang

<img
    src="./assets/yini-yola-lying-down.svg"
    alt="Yola, the YINI Arctic fox mascot"
    title="Yola, the YINI Arctic fox mascot"
    align="right"
    width="35%"
/>

**YINI** is an INI-inspired configuration format designed for humans to write and read. It combines familiar `key = "value"` assignments with typed values and nested sections - without relying on indentation to define structure.

Compared to existing formats, YINI is:
- **More expressive** than INI.
- **Simpler** than YAML.
- **Less repetitive** than TOML.
- **Less verbose** than JSON and XML.

```ini
@yini

^ App
name    = "Nebula"
isDebug = false
logPath = "./logs/nebula.log"

^^ Features // Sub-section of App
list = ["search", "dark-mode"]

^ Server
host   = "0.0.0.0"
port   = 8080
limits = { rpm: 1200, burst: 60 }  // An inline object
```


**Key Mechanics:**

- **Explicit nesting:** Section depth is defined by the number of `^` symbols (e.g., `^` for top-level, `^^` for nested), making indentation optional.
- **Lenient vs. strict:** Files run in a flexible lenient mode by default, or an optional strict mode requiring a single top-level section and an `/END` marker.

---

## Editor support

- **VS Code.** Open **Extensions**, search for [YINI Syntax Highlighting](https://marketplace.visualstudio.com/items?itemName=yini-lang.yini-syntax-highlighting), and click **Install**. Then open a `.yini` file.
- **Notepad++.** Open the [YINI XML file](https://github.com/YINI-lang/yini-syntax-highlighting/blob/main/notepadplusplus/YINI_byYINI-lang.xml) on GitHub and click **Download raw file**. In Notepad++, go to **Language → User Defined Language → Define your language…**, click **Import…**, and select the downloaded file. Restart Notepad++ and open a `.yini` file. If highlighting doesn’t appear, choose **Language → YINI**.

---

## Try it now

Try the example in the [YINI Playground](https://yini-lang.org/playground/?utm_source=github&utm_campaign=yini_page&utm_content=readme_try&utm_medium=referral), or save it as `config.yini` and use one of the tools below.

### Command line

Requires Node.js 22 or later. Parse the file and print the result as JSON:

```bash
npx yini-cli parse config.yini
```

### Python

Requires Python 3.10 or later. Install the Python parser, allowing prerelease versions, then parse the file:

```bash
python -m pip install --pre yini-parser
python -c "from yini_parser import load; print(load('config.yini'))"
```

### Node.js / TypeScript

Requires Node.js 20 or later. To use YINI in your application, install the Node.js / TypeScript parser:

```bash
npm install yini-parser
```

See the [parser documentation](https://yini-lang.org/tools/yini-parser-ts/?utm_source=github&utm_campaign=yini_page&utm_content=readme_try&utm_medium=referral) for usage examples.

### Go

Requires Go 1.22 or later. In your Go module, install the Go parser (beta):

```bash
go get github.com/YINI-lang/yini-parser-go@latest
```

See the [Go parser documentation](https://github.com/YINI-lang/yini-parser-go) for usage examples.

For a walkthrough, see the [Getting Started](https://yini-lang.org/use-yini/get-started/?utm_source=github&utm_campaign=yini_page&utm_content=readme_try&utm_medium=referral) guide.

---

## Comparisons

<details>
<summary>Compare a configuration across formats</summary>

Here is a small application configuration in YINI.

```ini
@yini

^ Application
name = "Demo Application"
version = "1.0.0"
debug = true

^^ Server
host = "localhost"
port = 8080

^^^ Logging
level = "info"
file = "./app.log"
```

Here are the same settings in JSON.

```json
{
    "Application": {
        "name": "Demo Application",
        "version": "1.0.0",
        "debug": true,
        "Server": {
            "host": "localhost",
            "port": 8080,
            "Logging": {
                "level": "info",
                "file": "./app.log"
            }
        }
    }
}
```

Or this YAML:

```yaml
Application:
    name: Demo Application
    version: "1.0.0"
    debug: true
    Server:
        host: localhost
        port: 8080
        Logging:
            level: info
            file: ./app.log
```

Or this TOML:

```toml
[Application]
name = "Demo Application"
version = "1.0.0"
debug = true

[Application.Server]
host = "localhost"
port = 8080

[Application.Server.Logging]
level = "info"
file = "./app.log"
```

Or this XML:

```xml
<Application>
    <name>Demo Application</name>
    <version>1.0.0</version>
    <debug>true</debug>
    <Server>
        <host>localhost</host>
        <port>8080</port>
        <Logging>
            <level>info</level>
            <file>./app.log</file>
        </Logging>
    </Server>
</Application>
```

In XML, the consuming application or schema defines how text values such as `true` and `8080` are interpreted.

Or this INI:

```ini
[Application]
name = Demo Application
version = 1.0.0
debug = true

[Application.Server]
host = localhost
port = 8080

[Application.Server.Logging]
level = info
file = ./app.log
```

In this INI example, dotted section names are a naming convention rather than built-in nesting. The consuming application determines how to interpret the section names and convert text values to numbers or booleans.

</details>

---

## Why does YINI exist?

YINI combines INI-style assignments with explicit nesting, comments, and typed values. Its section markers show the structure even when indentation changes. It is intended for configuration people write and review; established formats may fit better when a project already depends on their tooling.

---

## Who is YINI for?

If you write or maintain configuration that people edit by hand, YINI may be useful to explore for an app, service, or internal tool. If you're comparing formats or building tooling, you're welcome here too. Feel free to try the example, ask a question, or share what you find.

---

## Project status

The [YINI specification](https://yini-lang.org/refs/specification/?utm_source=github&utm_campaign=yini_page&utm_content=readme_project_status&utm_medium=referral) is at `1.0.0-RC.7`, released on November 14, 2026; the final `1.0.0` format release is still ahead. See the [RC7 release notes](https://github.com/YINI-lang/YINI-spec/releases/tag/v1.0.0-rc.7).

The TypeScript parser and CLI are available, the Python parser is a release candidate, and the Go parser is in beta. YINI is best suited to experimentation and controlled projects for now. Check each tool's release notes for specification support and test it against your needs before adopting it.

---

## Main repositories

### Tools, examples, and documentation

* **[yini-cli](https://github.com/YINI-lang/yini-cli)** — Check and convert YINI files from the command line.
* **[yini-demo-apps](https://github.com/YINI-lang/yini-demo-apps)** (source code) — Small example apps that use YINI for their settings.
* **[yini-syntax-highlighting](https://github.com/YINI-lang/yini-syntax-highlighting)** — Syntax highlighting for YINI files in VS Code and other editors that support TextMate grammars.
* **[yini-homepage](https://github.com/YINI-lang/yini-homepage)** — The YINI website, with guides, examples, and the online playground.

### Parsers

* **[yini-parser-typescript](https://github.com/YINI-lang/yini-parser-typescript)** — Read YINI files in Node.js apps written in JavaScript or TypeScript.
* **[yini-parser-python](https://github.com/YINI-lang/yini-parser-python)** — Read YINI files in Python apps.
* **[yini-parser-go](https://github.com/YINI-lang/yini-parser-go)** (beta) — Read YINI files in Go apps.

### Specification and tests

* **[YINI-spec](https://github.com/YINI-lang/YINI-spec)** — The rules for writing and reading YINI files.
* **[yini-test-suite](https://github.com/YINI-lang/yini-test-suite)** — Shared tests that check whether parsers follow the YINI rules.

For documentation and examples, visit [yini-lang.org](https://yini-lang.org/?utm_source=github&utm_campaign=yini_page&utm_content=readme_project_links&utm_medium=referral). See also [third-party and other YINI tools](https://github.com/YINI-lang/YINI-spec/wiki/Get-YINI-Tools).

⭐ If you find YINI useful, consider starring [YINI-spec](https://github.com/YINI-lang/YINI-spec) or the repository for a tool  
you use. A star can help others discover YINI on GitHub 🙂

---

## Questions and feedback

Questions are welcome. For help with YINI syntax, usage, or the project, start a thread in [YINI-lang Discussions](https://github.com/orgs/YINI-lang/discussions). If you find a parser or tool bug, open an issue in that repository. For specification errors or unclear rules, use [YINI-spec issues](https://github.com/YINI-lang/YINI-spec/issues).

---

## Contributing

Contributions are welcome, including test cases, documentation fixes, examples, and review of specification edge cases. Start with the relevant repository's README or issues.

---

## Philosophy

YINI is built around a simple idea:

> Configuration should be clear to humans and predictable for tools.

The format favors explicit structure over hidden behavior, readability over cleverness, and consistency over shortcuts.

---

## Creator & Maintainer

YINI was created by Marko K. Seppänen, a software engineer
with an MSc in Software Engineering and Technology from
Chalmers University of Technology (Gothenburg, Sweden), specialising in
Programming Languages.

He has been programming since the mid-1980s and has over
nine years of professional software development experience,
primarily through consulting work, including work with
Volvo Technology, Scale AI, and Plejd.

[More about YINI and its creator](https://yini-lang.org/?utm_source=github&utm_campaign=yini_page&utm_content=readme_creator&utm_medium=referral)

---

## License

Licenses vary by repository. See each repository’s `LICENSE` file for the applicable terms.

<details>
<summary>Licenses by repository</summary>

| Repository             | License |
|------------------------|---------|
| YINI-spec              | Apache License 2.0 |
| yini-test-suite        | Apache License 2.0 |
| yini-parser-typescript | Apache License 2.0 |
| yini-parser-python     | Apache License 2.0 |
| yini-parser-go         | MIT License |
| yini-cli               | Apache License 2.0 |
| yini-demo-apps         | MIT License |
| yini-syntax-highlighting | MIT License |
| yini-homepage          | MIT License |

</details>

---

[yini-lang.org](https://yini-lang.org/?utm_source=github&utm_campaign=yini_page&utm_content=readme_footer&utm_medium=referral)
