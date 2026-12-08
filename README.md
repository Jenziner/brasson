# BRASSON

**A method and a set of AI agents: from AI-assisted business modelling to a running implementation.**

> **Deutsch:** Die vollständige Anleitung (zunächst nur auf Deutsch) beginnt hier: [docs/de/README.md](docs/de/README.md)

BRASSON (the name is a steampunk nod to a city of machines) guides a business case from the first idea to an implementation on a chosen platform. Each step is carried out in a chat with an AI agent. The agents are rule sets stored in GitHub repositories. They write their results as pull requests into *your* project repository. You decide, you approve, you merge.

## The path

Every BRASSON path has the same four steps. The second one is a conscious human decision:

1. **Use-case documentation:** always technology-neutral.
2. **Platform decision:** a human decision. Which technology will implement this?
3. **Specification:** always specific to the chosen platform.
4. **Implementation:** the configuration or code for that platform.

The ActaNova path is the first one that has been built with AI agents. The overall process is ready to be applied to other technologies. Dashed boxes below are illustrative examples, not yet built.

```mermaid
flowchart LR
  A["1 Use-case documentation<br/>Scriba (ucg) - technology-neutral"] --> D{{"2 Platform decision"}}
  D --> B1["3 ActaNova specification<br/>Mensor (ans)"] --> C1["4 GeKonf transport files<br/>Machinator (and)"]
  D -.-> B2["3 Web app specification<br/>Node.js / JavaScript"] -.-> C2["4 Web application code"]
  D -.-> B3["3 UiPath specification"] -.-> C3["4 UiPath automation"]
  D -.-> B4["3 SAP specification"] -.-> C4["4 SAP configuration<br/>and transport"]
```

Configuration is treated like code: versioned, reviewed and tested. The same holds for ITIL-style change management of configurations as for programmed applications.

## The agents

| Step | Role | Agent repository | Path | Output |
|---|---|---|---|---|
| 1 | **Scriba** | [Jenziner/ucg](https://github.com/Jenziner/ucg) (UseCase Generator) | generic | Approved use-case documentation in `docs/` |
| 3 | **Mensor** | [Jenziner/ans](https://github.com/Jenziner/ans) (ActaNova Specification Generator) | ActaNova | ActaNova specification in `spec/` |
| 4 | **Machinator** | [Jenziner/and](https://github.com/Jenziner/and) (ActaNova GeKonf Developer) | ActaNova | Excel transport files in `code/` |
| accompanying | **Kontaktor** (planned) | this repository | generic | Coaching through the method |

A *GeKonf* (Geschäftskonfiguration) is a set of related Excel transport files that generate the configuration elements in ActaNova with which one specific business task is ideally supported. Worked example: [Jenziner/baht-Zulassungen](https://github.com/Jenziner/baht-Zulassungen) (fictional federal office BAHT, public repository).

More agents may join later, for other platforms or programming languages. Their roles follow the same pattern: a Mensor specifies for a platform, a Machinator implements it.

## Principles

- The latest rules always live in the agent repositories. This repository never copies prompts; it points to them.
- Every step ends with a conscious yes from a human (gate). Nothing is approved or merged without it.
- Agents never create repositories. A human creates the project repository.
- Agents write only via pull requests, after confirmation. A human merges.
- Each agent prompt is pinned to a release tag. Use the tag documented in the agent's README.
- Only unclassified data (Swiss data protection) belongs in these chats and repositories.

## Limits

The ucg agent is generic and can be used for any target. The limits of the ActaNova path (ans and and) are listed in [docs/de/06-versions-and-limits.md](docs/de/06-versions-and-limits.md). Important: many ActaNova business objects, process elements and field rules are not yet supported.

## Related approaches

Writing a specification before code is a widespread pattern, known as spec-driven development:

- [GitHub Spec Kit](https://github.github.com/spec-kit/) works through Specify, Plan, Tasks, Implement and Converge. The specification describes what and why; the tech stack is chosen in the plan.
- [Kiro](https://kiro.dev/docs/specs/) works through requirements, design and tasks.
- Martin Fowler's [overview](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) distinguishes spec-first, spec-anchored and spec-as-source.

BRASSON differs in three ways. The platform decision is an explicit gate between the technology-neutral requirements and the platform-specific specification. The target is often a configuration rather than program code, produced by a deterministic generator and never corrected by hand. And approval is designed for domain experts: profiles, reading versions and confirmations in the chat.

## Glossary

| Term | Meaning |
|---|---|
| Path | The sequence of steps for one target platform |
| Platform decision | Conscious decision, after the use-case documentation, on which technology implements the solution |
| Gate | A point where a human must explicitly confirm before work continues |
| Slice (Durchstich) | A small part of the solution that is specified and implemented end to end |
| GeKonf | Business configuration for ActaNova (set of Excel transport files) |

## Status

Work in progress. The guide is written in German first; an English version follows.

Contact for productive use (for example a repository in the Swiss Government GitHub organisation): the author of this guide, [Jenziner](https://github.com/Jenziner).
