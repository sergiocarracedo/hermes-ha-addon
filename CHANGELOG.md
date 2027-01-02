# Changelog

## 2027.1.1-1

- Update Hermes Agent to [v1.1.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.3).


- Update Hermes Agent to [v1.1.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.2).


- Update Hermes Agent to [v1.1.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.1).


- Update Hermes Agent to [v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0).


- Update Hermes Agent to [v1.0.8](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8).


- Update Hermes Agent to [v1.0.7](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.7).


- Update Hermes Agent to [v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.6).


- Update Hermes Agent to [v1.0.4](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.4).


- Update Hermes Agent to [v1.0.3](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.3).


- Update Hermes Agent to [v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2).


- Update Hermes Agent to [v1.0.1](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.1).


- Update Hermes Agent to [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0).


- Update Hermes Agent to [v0.23.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6).


- Update Hermes Agent to [v0.23.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5).


- Update Hermes Agent to [v0.23.4](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.4).


- Update Hermes Agent to [v0.23.3](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.3).


- Update Hermes Agent to [v0.23.2](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.2).


- Update Hermes Agent to [v0.23.1](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.1).


- Update Hermes Agent to [v0.23.0](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.0).


- Update Hermes Agent to [v0.22.7](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.7).


- Update Hermes Agent to [v0.22.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.6).


- Update Hermes Agent to [v0.22.5](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.5).


- Publish add-on changes.


- Exclude regenerable Hermes execution environments from app backups.

## 2026.10.21-1

- Update Hermes Agent to [v0.22.4](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.4).


- Update Hermes Agent to [v0.22.2](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.2).


- Update Hermes Agent to [v0.22.1](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.1).


- Update Hermes Agent to [v0.22.0](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.0).


- Update Hermes Agent to [v0.21.7](https://github.com/NousResearch/hermes-agent/releases/tag/v0.21.7).


- Publish add-on changes.

- Update Hermes Agent to [v0.21.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.21.6).


- Install curl in the add-on container.

## 2026.9.24-10

- Install nano in the add-on container.

## 2026.9.24-9

- Export the Hermes virtual environment path from the login shell profile used by the terminal.

## 2026.9.24-8

- Add the Hermes virtual environment to the shell PATH and define the `ll` alias in login shells.

## 2026.9.24-7

- Forward all dashboard proxy headers in the same nginx location; preserve the valid loopback Origin for PTY chat WebSockets.

## 2026.9.24-6

- Forward the dashboard WebSocket Origin as the loopback upstream origin so embedded PTY chat passes Hermes' origin validation.

## 2026.9.24-5

- Avoid protocol-relative `//api/...` URLs in Hermes' lazy chunk preloader.

## 2026.9.24-4

- Inject an ingress-aware base URL so lazy dashboard resources resolve against the Home Assistant origin.

## 2026.9.24-3

- Rewrite lazy-loaded JavaScript chunk paths through the Home Assistant ingress prefix.

## 2026.9.24-2

- Forward each ingress request using its upstream Host header so Hermes accepts the dashboard Host validation.

## 2026.9.24-1

- Initial Home Assistant add-on using Hermes Agent `v2026.9.24`.
- Hermes dashboard ingress with a floating terminal link.
- Multi-architecture image publication through GHCR.
