---
title: "CoRenameAgent: A Human-In-The-Loop, Multi-Agent Tool for Coordinated Rename Refactoring"
description: 'CoRenameAgent, a multi-agent tool that finds and renames all related identifiers after a developer renames one of them.'
authors: '<i>Abhiram Bellur, Mohammed Raihan Ullah, Fraol Batole, Mohit Kansara, Masaharu Morimoto, Kai Ishikawa, Haifeng Chen, Helena Klause, Yaroslav Zharov, Timofey Bryksin, Tien N. Nguyen, Hridesh Rajan, Nikolaos Tsantalis, and Danny Dig</i>'
status: "published"
collection: publications
permalink: /publications/2026-07-09-multi-agent-rename
date: 2026-07-09
venue: "the proceedings of <b>FSE'26</b>"
pdf: 'https://arxiv.org/abs/2601.00482'
paperurl: 'https://doi.org/10.1145/3803437.3806418'
data: 'https://renameagent.netlify.app/artifacts/datasets.zip'
tool: 'https://renameagent.netlify.app/'
video: 'https://www.youtube.com/watch?v=C4GGvCHEf5M'
level: "A*"
counter_id: 'C66'
abstract: "<p><b>Abstract</b>. The primary value of AI agents in software development lies in their ability to extend the developer's capacity for reasoning and action, not to supplant human involvement. To showcase how to use agents working in tandem with developers, we designed a novel approach for carrying out coordinated renaming. Coordinated renaming, where a single rename refactoring triggers refactorings in multiple, related identifiers, is a frequent yet challenging task. Developers must manually propagate these rename refactorings across numerous files and contexts, a process that is both tedious and highly error-prone. State-of-the-art heuristic-based approaches produce an overwhelming number of false positives, while vanilla Large Language Models (LLMs) provide incomplete suggestions due to their limited context and inability to interact with refactoring tools. This leaves developers with incomplete refactorings or burdens them with filtering too many false positives. Coordinated renaming is exactly the kind of repetitive task that agents can significantly reduce the developers' burden while keeping them in the driver's seat.</p><p>We designed, implemented, and evaluated the first multi-agent framework that automates coordinated renaming. It operates on a key insight: a developer's initial refactoring is a clue to infer the scope of related refactorings. Our Scope Inference Agent first transforms this clue into an explicit, natural-language Declared Scope. The Planned Execution Agent then uses this as a strict plan to identify program elements that should undergo refactoring and safely executes the changes by invoking the IDE's own trusted refactoring APIs. Finally, the Replication Agent uses it to guide the project-wide search. We first conducted a formative study on the practice of coordinated renaming in 609K commits in 100 open-source projects and surveyed 205 developers ...</p>"
---