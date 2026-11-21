# PyVISA Agent Skill

![PyVISA agent skill: VISA Resources, Instrument I/O, Backends + APIs](.github/readme-banner.png)

Gives Claude Code, Codex and other coding agents the PyVISA documentation and API as 2,473 reference pages, for controlling laboratory instruments from Python over VISA: the ResourceManager, GPIB, USB, serial, TCPIP and VXI resources, read, write and query, ASCII and binary transfers, termination and timeouts, attributes, constants and status codes, events, the VISA shell, the NI-VISA and pyvisa-py backends and the low-level VISA library API, with excerpts of PyVISA's implementation.

**Status: early draft.** The reference pages are in place; scripts, assets and evaluations will be added over time.

## Install

```sh
npx skills add LevyBytes/AI-SKILL-pyvisa -g
```

This installs the skill as `pyvisa` for each coding agent it finds on your computer; without `-g` it goes into the current project only. The command needs Node.js 22.20 or later.

<details>
<summary>Install without Node.js</summary>

Clone the repository into your agent's skills folder:

| Agent | Command |
| --- | --- |
| Claude Code | `git clone https://github.com/LevyBytes/AI-SKILL-pyvisa ~/.claude/skills/pyvisa` |
| Codex | `git clone https://github.com/LevyBytes/AI-SKILL-pyvisa ~/.agents/skills/pyvisa` |

</details>

## Use

Ask your agent about PyVISA as usual; it loads the skill when a task matches. You can also call it by name with `/pyvisa` in Claude Code or `$pyvisa` in Codex.

- "How do I set the read and write termination and a timeout for a serial instrument?"
- "How do I read a waveform as binary values with `query_binary_values`?"
- "Should I use NI-VISA or the pyvisa-py backend, and how do I select one?"
- "How do I list connected instruments in the VISA shell and send `*IDN?`?"
- "What does the status code `VI_ERROR_TMO` mean?"

## What's inside

| Area | Pages | Covers |
| --- | ---: | --- |
| [Guides](references/guides/guides-index.md) | 88 | Installing PyVISA and a VISA backend, choosing a backend, discovering and querying instruments, termination and timeouts, ASCII and binary transfers, debugging responses, events, the VISA shell, writing a backend, migrating from older PyVISA versions |
| [ResourceManager](references/resource-manager/resource-manager-and-resource-information-api-index.md) | 32 | Listing resources and their information, opening and closing resources, the last status |
| [Resource classes](references/resources/resource-class-apis-api-index.md) | 1,017 | Message-based and register-based resources and the GPIB, USB, serial, TCPIP, VXI, PXI and FireWire instrument, interface, socket, raw and memory classes |
| [Constants and status codes](references/constants/constants-api-index.md) | 1,127 | Enumerations, attributes by interface, event types, status and error codes |
| [VISA library](references/visa-library/visa-library-base-low-level-api-index.md) | 199 | The low-level API: sessions and configuration, message I/O, memory and registers, events and bus control |
| [Backends](references/backends/highlevel-implementation-index.md) | 8 | Implementation excerpts for backend discovery, wrapper resolution and opening the VISA library |

Match the resource class, backend and PyVISA version to the installation, and confirm the instrument's address, termination, timeout and transfer settings before applying an example. Hardware behavior depends on the connected instrument and its driver stack.

## When agents load this skill

Use when working with PyVISA instrument control over VISA: ResourceManager, GPIB, USB, serial/RS-232, TCPIP/Ethernet, resource classes, read/write/query, ASCII/binary transfers, timeouts and termination, attributes/constants/status codes, events, the VISA shell, NI-VISA/pyvisa-py backends, low-level API or bundled implementation excerpts. Not for unrelated instrument libraries or general Python.

## The work behind the references

API reference prose and implementation excerpts are organized into separate, descriptive routes. The editorial pass clarified indexes that could not be told apart and kept the linked prerequisites, version context and source licensing around the technical material.

## Contributing

Pull requests are accepted from approved contributors only. To propose a fix or a feature, first open an issue that describes the change your pull request would make, such as a page that no longer matches PyVISA's API or a backend behavior that changed, and the PyVISA documentation it should match. The maintainer reviews the issue and your GitHub account, then approves or declines. New maintainers are approved the same way. See [CONTRIBUTING](.github/CONTRIBUTING.md).

## Sources and license

Skill reference documentation is interpreted content for use in open source projects. Check against [official documentation sources](https://pyvisa.readthedocs.io/en/latest/) when dealing with defects or issues that may come up from interpreting this skill's references.

Licensed under **Apache-2.0**; see [LICENSE](LICENSE). Part of the [Agent Kaizen](https://github.com/LevyBytes/agent-kaizen) skill library.
