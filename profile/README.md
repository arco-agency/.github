# Arco

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/arco-agency/.github/main/profile/assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/arco-agency/.github/main/profile/assets/hero-light.svg" />
    <img src="https://raw.githubusercontent.com/arco-agency/.github/main/profile/assets/hero-light.svg" width="1100" alt="Arco — open-source tools for coding agents: skillchain and skills" />
  </picture>
</p>

<p align="center">
  <a href="https://consultingarco.com"><b>Arco website</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/arco-agency/skillchain"><b>skillchain</b></a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/arco-agency/skills"><b>skills</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-maintaining%20skillchain-0F766E?style=flat-square&labelColor=1F2937" alt="Status: maintaining skillchain" />
  <img src="https://img.shields.io/github/actions/workflow/status/arco-agency/skillchain/ci.yml?branch=main&style=flat-square&label=skillchain%20CI" alt="skillchain CI status" />
  <img src="https://img.shields.io/github/actions/workflow/status/arco-agency/skills/ci.yml?branch=main&style=flat-square&label=skills%20CI" alt="skills CI status" />
  <img src="https://img.shields.io/github/license/arco-agency/skillchain?style=flat-square&label=license" alt="MIT license" />
</p>

Arco builds open-source tools for coding-agent infrastructure. Our main project is [skillchain](https://github.com/arco-agency/skillchain), an offline CLI that audits Agent Skills and MCP servers before a coding agent loads them: it checks specifications, scans for prompt injection and leaked secrets, estimates token cost, writes a deterministic `skills.lock.json` and fails when an installed copy drifts.

<p align="center">
  <code>validate → scan → budget → lock → install → verify</code>
</p>

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <b><a href="https://github.com/arco-agency/skillchain">skillchain</a></b><br/>
      <sub>Audits and locks Agent Skills and MCP servers before a coding agent loads them.</sub><br/><br/>
      Validates spec conformance, flags prompt injection, leaked secrets and dangerous permissions, estimates token budgets, writes deterministic lockfiles and verifies that installed copies haven't changed. Runs offline and exits non-zero on findings, so it works as a CI gate.<br/><br/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white" alt="Bun" />
      <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
    </td>
    <td width="50%" valign="top">
      <b><a href="https://github.com/arco-agency/skills">skills</a></b><br/>
      <sub>A small, curated set of Agent Skills.</sub><br/><br/>
      Every skill is validated, scanned and locked with skillchain before it reaches <code>main</code>. Skills follow the Agent Skills specification and install through the same lockfile flow.<br/><br/>
      <img src="https://img.shields.io/badge/Agent%20Skills-0F766E?style=flat-square" alt="Agent Skills" />
      <img src="https://img.shields.io/badge/MCP-111827?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
    </td>
  </tr>
</table>

## Toolbox

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white" alt="Bun" />
  <img src="https://img.shields.io/badge/MCP-111827?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/Agent%20Skills-0F766E?style=flat-square" alt="Agent Skills" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
</p>

## Principles

- **Offline by default.** Checks run on files you point them at; no telemetry and no phone-home.
- **Compose with standards.** We build on the [Agent Skills specification](https://agentskills.io/specification) and the [MCP registry `server.json` schema](https://github.com/modelcontextprotocol/registry) instead of parallel formats.
- **Reproducible installs.** The deterministic `skills.lock.json` records folder hashes, licenses, sources and commits; verification fails on drift or tampering.
- **Tests before claims.** Every rule starts as a failing case, and CI runs typecheck, tests and self-validation on every push.

## Contributing

Open an issue before a pull request; see [CONTRIBUTING.md](https://github.com/arco-agency/.github/blob/main/CONTRIBUTING.md). Report vulnerabilities privately through [SECURITY.md](https://github.com/arco-agency/.github/blob/main/SECURITY.md).

## About

Arco is a software studio in Rio de Janeiro. The open-source work lives here; the studio site is [consultingarco.com](https://consultingarco.com).

Maintained by [João Pedro Cardozo](https://github.com/jpcardozx) · [Portfolio](https://consultingarco.com/jpcardozx)
