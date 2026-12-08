# BRASSON

**From AI-assisted business modelling to a running implementation.**

BRASSON is a small "city" of AI agents (the name is a steampunk nod). Each agent is a rule set in its own GitHub repository. You load it into a project/space of your AI tool, talk to it in chat, and it writes the results as pull requests into *your* project repository. You stay the decision maker: nothing is approved or merged without your explicit confirmation.

> **Deutsch:** Die vollstaendige Anleitung (zunaechst nur auf Deutsch) beginnt hier: [docs/de/README.md](docs/de/README.md)

## The chain

| Step | Agent | Repository | Input | Output |
|---|---|---|---|---|
| 1 | UseCase Generator (ucg) | [Jenziner/ucg](https://github.com/Jenziner/ucg) | Idea, existing documents | Approved use-case documentation (technology-neutral) in `docs/` |
| 2 | ActaNova Specification Generator (ans) | [Jenziner/ans](https://github.com/Jenziner/ans) | Approved use cases | ActaNova specification in `spec/` |
| 3 | ActaNova GeKonf Developer (and) | [Jenziner/and](https://github.com/Jenziner/and) | Decided specification | Excel transport files in `code/` |

Use them in this order. Step 1 is technology-neutral. Steps 2 and 3 are specific to ActaNova and produce a *GeKonf* (Geschaeftskonfiguration): a set of Excel transport files that generate the configuration elements with which one specific business task is supported in ActaNova. More agents (other target platforms, programming languages) may join later.

Worked example: [Jenziner/baht-Zulassungen](https://github.com/Jenziner/baht-Zulassungen) (fictional federal office BAHT, public repository).

## Principles

- The latest rules always live in the agent repositories. This guide never copies prompts; it points to them.
- Agents never create repositories. A human creates the project repository.
- Agents write only via pull requests, after confirmation. A human merges.
- Version pinning: each agent prompt points to a release tag. Use the tag documented in the agent's README.
- Only unclassified data (Swiss data protection) belongs in these chats and repositories.

## Status

Work in progress. Guide part 1 covers prerequisites, a GitHub quickstart and setup for Perplexity, ChatGPT and Claude. Usage, the DCMT hand-over, versions and limits, troubleshooting and a training exercise follow.

Contact for productive use (e.g. a repository in the Swiss Government GitHub organisation): the author of this guide, [Jenziner](https://github.com/Jenziner).
