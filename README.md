<img src=".github/banner.svg" width="100%" alt="Maven Tailwind Plugin: Tailwind CSS v4 without Node.js">

[![Maven Central](https://img.shields.io/maven-central/v/io.github.4ndreidev/tailwind-maven-plugin?labelColor=1f1740&color=00743c)](https://central.sonatype.com/artifact/io.github.4ndreidev/tailwind-maven-plugin)
[![License: MIT](https://img.shields.io/badge/license-MIT-00743c?labelColor=1f1740)](LICENSE)

Compile Tailwind CSS v4 as part of your Maven build, without installing Node.js or npm. It works with Spring Boot and any other Maven project that serves static files.

The plugin downloads the official [standalone Tailwind CLI](https://tailwindcss.com/blog/standalone-cli) for your operating system, caches it and runs it during `mvn package`.

Requires Java 17+ and Maven 3.6+.

## Quick start

**1. Add the plugin to your `pom.xml`:**

```xml
<build>
    <plugins>
        <plugin>
            <groupId>io.github.4ndreidev</groupId>
            <artifactId>tailwind-maven-plugin</artifactId>
            <version>1.2.0</version>
            <executions>
                <execution>
                    <goals>
                        <goal>compile</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

**2. Create the input file:**

```bash
mvn tailwind:init
```

This writes `src/main/resources/static/css/input.css` with `@import "tailwindcss";`. If the file already exists, it is left alone.

**3. Link the compiled CSS in your templates:**

```html
<link rel="stylesheet" href="/tailwind.css">
```

**4. Run your application:**

```bash
mvn spring-boot:run
```

While you work on the templates, keep this running in a second terminal to recompile the CSS on every change:

```bash
mvn tailwind:watch
```

Step-by-step guide with Thymeleaf and JTE: [English](https://andcim.dev/blog/en/tailwindcss-v4-spring-boot/) · [Español](https://andcim.dev/blog/es/tailwindcss-v4-spring-boot/)

## Goals

| Goal | What it does | Default phase |
|---|---|---|
| `tailwind:init` | Creates `input.css`. Run it once. | Run it by hand |
| `tailwind:compile` | Compiles the CSS, minified. | `generate-resources` |
| `tailwind:watch` | Recompiles on every change, not minified. | Run it by hand |
| `tailwind:download` | Downloads the Tailwind CLI without compiling. | `initialize` |

## Configuration

Set these in the plugin's `<configuration>`, or on the command line with the property name.

| Parameter | Property | Default |
|---|---|---|
| `inputFile` | `tailwind.inputFile` | `src/main/resources/static/css/input.css` |
| `outputFile` | `tailwind.outputFile` | `target/classes/static/tailwind.css` |
| `minify` | `tailwind.minify` | `true` in `compile`, `false` in `watch` |
| `tailwindVersion` | `tailwind.version` | `v4.3.3` |
| `downloadDirectory` | `tailwind.downloadDirectory` | `~/.m2/tailwindcss` |
| `baseUrl` | `tailwind.baseUrl` | `https://github.com/tailwindlabs/tailwindcss/releases/download` |
| `forceDownload` | `tailwind.forceDownload` | `false` |

In the `pom.xml`:

```xml
<configuration>
    <inputFile>${project.basedir}/src/main/resources/css/styles.css</inputFile>
    <outputFile>${project.build.outputDirectory}/static/styles.css</outputFile>
    <tailwindVersion>v4.3.3</tailwindVersion>
</configuration>
```

On the command line:

```bash
mvn tailwind:compile -Dtailwind.minify=false
```

If GitHub is blocked on your network, point `baseUrl` to an internal mirror that keeps the same `<version>/<file>` layout.

## Is it the right tool for you?

It fits if you render HTML on the server (Thymeleaf, JTE, JSP) and only need Tailwind.

If your project already has an npm frontend, or you need Tailwind plugins from npm that the standalone CLI doesn't include, use [frontend-maven-plugin](https://github.com/eirslett/frontend-maven-plugin) instead.

## Supported platforms

| System | x64 | ARM64 |
|---|---|---|
| Linux (glibc) | Yes | Yes |
| macOS | Yes | Yes |
| Windows | Yes | No |

Alpine Linux and other musl distributions are not supported yet. In Docker, use a Debian or Ubuntu based image for the build stage.

## Troubleshooting

**`Tailwind input file not found`**
Run `mvn tailwind:init`, or check the path in `inputFile`.

**`No plugin found for prefix 'tailwind'`**
Maven only resolves the short `tailwind:` prefix when the plugin is in the `pom.xml` of the project where you run the command.

**`Critical error downloading Tailwind binary`**
Check that the machine can reach GitHub and that the version exists in the [Tailwind releases](https://github.com/tailwindlabs/tailwindcss/releases), with the leading `v`. If a download was cut short, repeat it:

```bash
mvn tailwind:download -Dtailwind.forceDownload=true
```

**The compiled CSS has no utility classes**
Check that `input.css` contains `@import "tailwindcss";` and that your templates are not listed in `.gitignore`, because Tailwind skips those files.

## Contributing

Found a bug or missing something? [Open an issue](https://github.com/4ndreiDev/maven-tailwind-plugin/issues). To try a local change, install the plugin in your own Maven repository:

```bash
mvn install -Dgpg.skip
```

Changes in each version are in the [changelog](CHANGELOG.md).

## License

[MIT](LICENSE). Made by [Andrei Cimpoeru](https://andcim.dev).

Tailwind CSS is a trademark of Tailwind Labs Inc. This project is not affiliated with them.
