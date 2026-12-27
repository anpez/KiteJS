<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="art/readme/hero-dark.svg">
    <img src="art/readme/hero-light.svg" width="100%" alt="KiteJS, a JavaScript engine for Kotlin Multiplatform. Kotlin and JavaScript talk to each other: Kotlin evaluates 6 * 7 and gets 42, and JavaScript calls the Kotlin function greet. Two engines: Rhino, pure Kotlin, and QuickJS, compiled C and faster. The artifacts are io.github.yuroyami:kitejs-rhino and kitejs-quickjs, version 0.9.1. Targets: Android, iOS, macOS, JVM, Linux, Windows, JS and Wasm.">
  </picture>
</p>

<p align="center">
  A JavaScript engine for Kotlin Multiplatform.<br>
  It runs scripts inside your app, from <code>commonMain</code>, without a browser or a web view.
</p>

<p align="center">
  <sub>AI tools wrote much of the code, tests and documentation in this project, under the
  direction and review of its author.</sub>
</p>

<p align="center">
  <a href="https://central.sonatype.com/artifact/io.github.yuroyami/kitejs-rhino"><img src="https://img.shields.io/maven-central/v/io.github.yuroyami/kitejs-rhino?label=Maven%20Central" alt="Maven Central"></a>
  <a href="https://yuroyami.github.io/KiteJS/"><img src="https://img.shields.io/badge/docs-yuroyami.github.io-1f6feb" alt="Docs"></a>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-2.5.0-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin 2.5.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MPL--2.0-blue" alt="License: MPL-2.0"></a>
</p>

<p align="center">
  <b><a href="https://yuroyami.github.io/KiteJS/">Documentation</a></b> ·
  <a href="https://yuroyami.github.io/KiteJS/api/">API reference</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

## Pick an engine

KiteJS has two engines behind one API. You can change the engine later and keep your code.

| | Rhino | QuickJS |
| --- | --- | --- |
| **What it is** | Mozilla Rhino, ported to Kotlin | QuickJS-ng, a C engine, compiled for each platform |
| **Speed** | Slower | 3 to 12 times faster in our tests on the JVM |
| **JavaScript** | ES5.1 and most of ES2015 and later | ES2023 and most of what came after |
| **Native code** | None | About 1 MB for each platform |
| **Memory limit** | No | Yes |

Take Rhino for small scripts and an app without native code. Take QuickJS when speed matters.
[Choosing an engine](docs/engines.md) compares them in full.

## Install

```kotlin
commonMain.dependencies {
    implementation("io.github.yuroyami:kitejs-rhino:0.9.1")
    // or
    implementation("io.github.yuroyami:kitejs-quickjs:0.9.1")
}
```

A multiplatform project needs Kotlin 2.5.0 or newer. The web needs [one more step](#good-to-know).
[Getting started](docs/getting-started.md) covers the Kotlin Toolchain, older Kotlin versions, Java and Swift.

## Run a script

```kotlin
KiteJs(Rhino).use { js ->
    val answer = js.evaluate("[1, 2, 3].map(n => n * 2).join()")
    println(answer.asString()) // 2,4,6
}
```

For the other engine, write `KiteJs(QuickJs)`. The rest stays the same.

## Give the script your own functions

```kotlin
KiteJs(Rhino).use { js ->
    js.global.function<String, String>("greet") { name -> "Hello, $name" }
    println(js.evaluate("greet('Kotlin')").asString()) // Hello, Kotlin
}
```

A script reaches only what you give it. It has no files, no network and no access to your classes.
You can also [share properties and objects](docs/host-objects.md).

## Stop a script that never ends

```kotlin
KiteJs(Rhino) { instructionBudget = 5_000_000 }.use { js ->
    js.evaluate("while (true) {}") // throws JsEngineError
}
```

You can also stop a script at a deadline or from a button. [Limits and safety](docs/limits.md) shows how to run
scripts that you do not trust.

## Guides

| I want to | Read |
| --- | --- |
| Set up a project | [Getting started](docs/getting-started.md) |
| Choose between Rhino and QuickJS | [Choosing an engine](docs/engines.md) |
| Read results, catch errors, use modules | [Evaluating scripts](docs/evaluating.md) |
| Share Kotlin functions and objects | [Binding host objects](docs/host-objects.md) |
| Use promises and `suspend` functions | [Promises and coroutines](docs/promises-and-coroutines.md) |
| Limit time, work and memory | [Limits and safety](docs/limits.md) |
| Control the clock and the time zone | [Dates and time zones](docs/dates-and-time-zones.md) |
| Know what a browser has and KiteJS does not | [Differences from a browser](docs/differences.md) |

## Good to know

- KiteJS is not at 1.0 yet, so the API can still change.
- It runs JavaScript, not web pages. There is no `document`, `fetch` or `setTimeout` unless you add them.
- Use an engine only on the thread that opened it. The `kitejs-coroutines` artifact takes care of this for you.
- On JS and Wasm, call `QuickJs.load()` once before you open QuickJS.
- On JS and Wasm, add the npm package [`@js-joda/timezone`](docs/dates-and-time-zones.md#javascript-and-webassembly-need-one-npm-package).
  Without it, dates know only UTC and fixed offsets.

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) covers the build, the tests and the comparison with the original Rhino. Bugs and
missing features are in the [issues](https://github.com/yuroyami/KiteJS/issues). For a security problem, read
[SECURITY.md](SECURITY.md).

## License

KiteJS is MPL-2.0, because it is a derivative of [Mozilla Rhino](https://github.com/mozilla/rhino).
[QuickJS-ng](https://github.com/quickjs-ng/quickjs), inside `kitejs-quickjs`, keeps its MIT license.
[NOTICE](NOTICE) lists every part.

Part of the Kite family: [KitePDF](https://github.com/yuroyami/KitePDF),
[ArchiveKodec](https://github.com/yuroyami/ArchiveKodec) and
[KiteAudio](https://github.com/yuroyami/KiteAudio).
