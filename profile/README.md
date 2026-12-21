# Sailantis

Sailantis brings together open-source developer tools and a commercial product.

Most of our open-source projects are MIT-licensed. Contributions, issues, and ideas are welcome; no CLA is required.

## Open-source projects

### Volucer — application server

Volucer is a cross-platform application server for PHP, Python, Ruby, and other runtimes. It provides HTTP/1.1, HTTP/2, and HTTP/3, routing, TLS with automatic ACME certificates, static file serving, and process supervision.

- [volucer](https://github.com/sailantis/volucer) — the server itself (Rust)
- [volucer-php-sdk](https://github.com/sailantis/volucer-php-sdk) — PHP worker SDK
- [volucer-python-sdk](https://github.com/sailantis/volucer-python-sdk) — Python worker SDK
- [volucer-ruby-sdk](https://github.com/sailantis/volucer-ruby-sdk) — Ruby worker SDK
- [volucer-cli](https://github.com/sailantis/volucer-cli) — command-line tools
- [volucer-php-plugin](https://github.com/sailantis/volucer-php-plugin) — PHP integration
- [laravel-volucer](https://github.com/sailantis/laravel-volucer), [symfony-volucer](https://github.com/sailantis/symfony-volucer), [spiral-volucer](https://github.com/sailantis/spiral-volucer), [azera-volucer](https://github.com/sailantis/azera-volucer) — framework bridges
- [volucer-competition](https://github.com/sailantis/volucer-competition) — benchmarks

### Azera — PHP framework

Azera is a PHP framework for building web applications and CLI tools. Its components can be used together or independently.

- [azera-framework](https://github.com/sailantis/azera-framework) — the framework
- [azera-app](https://github.com/sailantis/azera-app) — application skeleton
- [azera-aop](https://github.com/sailantis/azera-aop), [azera-cache](https://github.com/sailantis/azera-cache), [azera-log](https://github.com/sailantis/azera-log), [azera-queue](https://github.com/sailantis/azera-queue), [azera-auth](https://github.com/sailantis/azera-auth) — components
- [azera-roadrunner](https://github.com/sailantis/azera-roadrunner), [azera-swoole](https://github.com/sailantis/azera-swoole), [azera-volucer](https://github.com/sailantis/azera-volucer) — application-server adapters
- [azera-competition](https://github.com/sailantis/azera-competition) — competition course

### Clarity — PHP template engine

Clarity is a PHP template engine with sandboxing enabled by default and policy-based access controls for templates that need additional capabilities.

- [clarity-engine](https://github.com/sailantis/clarity-engine) — the engine
- [clarity-competition](https://github.com/sailantis/clarity-competition) — benchmarks

## Commercial product

- **[PhpThunder](https://github.com/sailantis/phpthunder)** — a PHP language server, debugger, and workflow extension for VS Code. It is a commercial product; licensing, downloads, and support are available at **[sailantis.com](https://sailantis.com)**.

## Contributing

Contributions to open-source repositories are for those projects and are not work for hire for PhpThunder or another commercial offering. Check each repository for its `CONTRIBUTING.md`; general guidelines:

- Open an issue to discuss substantial changes before submitting a pull request.
- Keep pull requests focused and include tests for new behavior where appropriate.
- Report security issues privately using the repository's *Security → Report a vulnerability* form.
