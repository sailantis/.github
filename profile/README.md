# Sailantis

**An umbrella for open-source developer tools, and one commercial product.**

Most of what lives here is MIT-licensed open source. Contributions, issues and ideas are welcome across all of it — no CLA, no paperwork, just normal pull requests.

## Open-source projects

### Volucer — application server

A cross-platform application server for PHP, Python, Ruby and more. One binary provides HTTP/1.1, HTTP/2 and HTTP/3, routing, TLS with automatic ACME certificates, static files, and process supervision.

- [volucer](https://github.com/sailantis/volucer) — the server itself (Rust)
- [volucer-php-sdk](https://github.com/sailantis/volucer-php-sdk) — PHP worker SDK
- [volucer-python-sdk](https://github.com/sailantis/volucer-python-sdk) — Python worker SDK
- [volucer-ruby-sdk](https://github.com/sailantis/volucer-ruby-sdk) — Ruby worker SDK
- [volucer-cli](https://github.com/sailantis/volucer-cli) — command-line tools
- [volucer-php-plugin](https://github.com/sailantis/volucer-php-plugin) — PHP integration
- [laravel-volucer](https://github.com/sailantis/laravel-volucer), [symfony-volucer](https://github.com/sailantis/symfony-volucer), [spiral-volucer](https://github.com/sailantis/spiral-volucer), [azera-volucer](https://github.com/sailantis/azera-volucer) — framework bridges
- [volucer-competition](https://github.com/sailantis/volucer-competition) — benchmarks

More at **[volucer.dev](https://volucer.dev)**.

### Azera — PHP framework

A lightweight, fast PHP framework for building modern web applications and CLI tools. Use as much or as little as you need.

- [azera-framework](https://github.com/sailantis/azera-framework) — the framework
- [azera-app](https://github.com/sailantis/azera-app) — application skeleton
- [azera-aop](https://github.com/sailantis/azera-aop), [azera-cache](https://github.com/sailantis/azera-cache), [azera-log](https://github.com/sailantis/azera-log), [azera-queue](https://github.com/sailantis/azera-queue), [azera-auth](https://github.com/sailantis/azera-auth) — components
- [azera-roadrunner](https://github.com/sailantis/azera-roadrunner), [azera-swoole](https://github.com/sailantis/azera-swoole), [azera-volucer](https://github.com/sailantis/azera-volucer) — application-server adapters
- [azera-competition](https://github.com/sailantis/azera-competition) — competition course

More at **[azera.dev](https://azera.dev)**.

### Clarity — PHP template engine

A fast, secure and expressive PHP template engine: sandboxed by default, with policy-based access when templates need more.

- [clarity-engine](https://github.com/sailantis/clarity-engine) — the engine
- [clarity-competition](https://github.com/sailantis/clarity-competition) — benchmarks

## Commercial product

- **[PhpThunder](https://github.com/sailantis/phpthunder)** — a PHP language server, debugger and workflow extension for VS Code. PhpThunder is a commercial product; licensing, downloads and support are at **[sailantis.com](https://sailantis.com)**. It is not part of the open-source projects above.

## Contributing

Open-source contributions are to the projects themselves — not work for hire for PhpThunder or any commercial offering. Each project has its own `CONTRIBUTING.md` where present; in short:

- Open an issue to discuss a bug or feature before a large pull request.
- Keep pull requests focused; tests are appreciated for new behavior.
- Report security issues privately via the repository's *Security → Report a vulnerability* form, not as a public issue.
