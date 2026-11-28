# Arco Agency

Small, tested open-source tools for agent infrastructure.

We build the unglamorous parts that make agent capabilities safe to adopt: validation, security
review, reproducible locks and installs. Everything is MIT, tested, and composed with open
standards rather than reinventing them.

## Projects

- **[skillchain](https://github.com/arco-agency/skillchain)** — supply-chain toolkit for Agent
  Skills and MCP servers: validate, scan, budget, lock, verify and install.
- **[skills](https://github.com/arco-agency/skills)** — a small, curated set of Agent Skills,
  validated and locked with skillchain.

## Principles

- Compose with standards: Agent Skills and the MCP registry's `server.json`.
- Reproducibility over convenience: deterministic locks and drift detection.
- Offline and private by default: no telemetry, no phone-home.
- Tests before claims: every rule has a failing case first.

## Contributing

See [CONTRIBUTING.md](https://github.com/arco-agency/.github/blob/main/CONTRIBUTING.md). Report
vulnerabilities through a private security advisory (see
[SECURITY.md](https://github.com/arco-agency/.github/blob/main/SECURITY.md)).

## License

MIT.