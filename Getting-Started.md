# Getting Started

## What you need

- **Linux x64 or Windows x64**: use the platform archive; it includes a Temurin JRE 25.
- **Any other platform**: use the universal archive with Java 25 or newer installed.
- A current browser with internet access. JRawr loads htmx from unpkg and hotlinks item icons from
  an external icon site.

JRawr is a local application. It stores characters on your machine and does not upload them.

## Download and extract

Download the latest archives from
[Releases](https://github.com/AdrianoBotti/JRawr/releases/latest).

| Archive | Java included | Platform |
|---|---|---|
| `JRawr-1.0.1-linux-x64.zip` | Yes, Temurin JRE 25 | Linux x64 |
| `JRawr-1.0.1-linux-x64.tar.gz` | Yes, Temurin JRE 25 | Linux x64 |
| `JRawr-1.0.1-windows-x64.zip` | Yes, Temurin JRE 25 | Windows x64 |
| `JRawr-1.0.1.zip` | No | Universal |
| `JRawr-1.0.1.tar.gz` | No | Universal |

Extract the whole archive. Keep `jrawr.jar`, the `data/` directory and the launcher together; the
launcher expects them next to each other.

## Run

On Linux:

```bash
./jrawr.sh
```

On Windows:

```bat
jrawr.bat
```

Then open <http://127.0.0.1:8080/>.

If Linux reports a permission error, make the launcher executable with
`chmod +x jrawr.sh` and run it again.

The launcher prints startup messages to the terminal. Keep that terminal open while JRawr runs;
closing it stops the application.

## Java selection

The platform launchers choose Java in this order:

1. `JRAWR_JAVA`, if set.
2. The bundled `runtime/bin/java` (or `runtime\bin\java.exe`).
3. `JAVA_HOME/bin/java`.
4. `java` on `PATH`.

JRawr requires **Java 25 or newer**. To use your own Java build:

```bash
JRAWR_JAVA=/path/to/java25/bin/java ./jrawr.sh
```

On Windows:

```bat
set JRAWR_JAVA=C:\path\to\java25\bin\java.exe
jrawr.bat
```

You can also replace the bundled `runtime/` directory with another Java 25 runtime, or delete it
to fall back to `JAVA_HOME` or `PATH`. The universal archive has no `runtime/` and always uses the
Java on your machine.

## Address, port and JVM options

| Setting | Default | Purpose |
|---|---|---|
| `JRAWR_ADDRESS` | `127.0.0.1` | Address the web server binds to |
| `JRAWR_PORT` | `8080` | Port the web server listens on |
| `JAVA_OPTS` | empty | Extra JVM options, such as memory settings |
| `JRAWR_JAVA` | unset | Path to the Java 25 executable |

Example:

```bash
JRAWR_PORT=9090 JAVA_OPTS="-Xmx2g" ./jrawr.sh
```

Only change `JRAWR_ADDRESS` if you understand that JRawr has no authentication. Do not expose it
to the public internet or an untrusted network.

## Where your data lives

Game data is read from `data/` inside the JRawr folder. Your own data is written outside the
application folder:

| Platform | User data directory |
|---|---|
| Linux | `${XDG_DATA_HOME:-$HOME/.local/share}/jrawr` |
| Windows | `%LOCALAPPDATA%\JRawr` |

The user data directory contains saved characters, saved talent specs, item filters, item costs
and fetched or custom items. Browser settings such as the selected icon source and appearance
theme are stored in your browser, not in the user data directory.

## Back up, update and uninstall

- **Back up**: copy the user data directory somewhere safe. That is enough to preserve your
  characters and item data.
- **Update**: extract the new release into a new folder and run it. Your user data directory is
  shared across versions, so your characters remain available. Keep a backup before a major
  update.
- **Uninstall**: delete the JRawr folder and, if you no longer want your data, the user data
  directory.

## Next steps

Open the application and read [[Build Editor]] to create or import your first character. For the
in-game exporter, see [[Files and Import]].
