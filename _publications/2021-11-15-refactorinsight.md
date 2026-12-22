---
title: "RefactorInsight: Enhancing IDE Representation of Changes in Git with Refactorings Information"
description: 'RefactorInsight, an IntelliJ IDEA plugin that finds refactorings in code changes and folds them in diffs, commits, and pull requests.'
authors: '<i>Zarina Kurbatova, Vladimir Kovalenko, Ioana Savu, Bob Brockbernd, Dan Andreescu, Matei Anton, Roman Venediktov, Elena Tikhomirova, and Timofey Bryksin</i>'
status: "published"
collection: publications
permalink: /publications/2021-11-15-refactorinsight
date: 2021-11-15
venue: "the proceedings of <b>ASE'21</b>"
pdf: 'https://arxiv.org/abs/2108.11202'
tool: 'https://github.com/JetBrains-Research/RefactorInsight'
video: 'https://www.youtube.com/watch?v=-6L2AKQ66nA'
paperurl: 'https://doi.org/10.1109/ASE51524.2021.9678646'
counter_id: 'C30'
level: 'A*'
abstract: "<p><b>Abstract</b>. Inspection of code changes is a time-consuming task that constitutes a big part of everyday work of software engineers. Existing IDEs provide little information about the semantics of code changes within the file editor view. Therefore developers have to track changes across multiple files, which is a hard task with large codebases.</p><p>In this paper, we present RefactorInsight, a plugin for IntelliJ IDEA that introduces a smart diff for code changes in Java and Kotlin where refactorings are auto-folded and provided with their description, thus allowing users to focus on changes that modify the code behavior like bug fixes and new features. RefactorInsight supports three usage scenarios: viewing smart diffs with auto-folded refactorings and hints, inspecting refactorings in pull requests and in any specific commit in the project change history, and exploring the refactoring history of methods and classes. The evaluation shows that commit processing time is acceptable: on median it is less than 0.2 seconds, which delay does not disrupt developers' IDE workflows.</p><p>RefactorInsight is available at <a href='https://github.com/JetBrains-Research/RefactorInsight'>https://github.com/JetBrains-Research/RefactorInsight</a>. The demonstration video is available at <a href='https://youtu.be/-6L2AKQ66nA'>https://youtu.be/-6L2AKQ66nA</a>.</p>"
---