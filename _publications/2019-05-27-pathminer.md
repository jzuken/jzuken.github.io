---
title: "PathMiner: A Library for Mining of Path-Based Representations of Code"
description: 'PathMiner, an open-source library for mining path-based representations of code for machine learning models.'
authors: '<i>Vladimir Kovalenko, Egor Bogomolov, Timofey Bryksin, and Alberto Bacchelli</i>'
status: "published"
collection: publications
key: true
permalink: /publications/2019-05-27-pathminer
date: 2019-05-27
venue: "the proceedings of <b>MSR'19</b>"
pdf: 'https://sback.it/publications/msr2019b.pdf'
paperurl: 'https://doi.org/10.1109/MSR.2019.00013'
tool: 'https://github.com/JetBrains-Research/astminer'
counter_id: 'C10'
level: 'A'
abstract: "<p><b>Abstract</b>. One recent, significant advance in modeling source code for machine learning algorithms has been the introduction of path-based representation - an approach consisting in representing a snippet of code as a collection of paths from its syntax tree. Such representation efficiently captures the structure of code, which, in turn, carries its semantics and other information. Building the path-based representation involves parsing the code and extracting the paths from its syntax tree; these steps build up to a substantial technical job. With no common reusable toolkit existing for this task, the burden of mining diverts the focus of researchers from the essential work and hinders newcomers in the field of machine learning on code. In this paper, we present PathMiner - an open-source library for mining path-based representations of code. PathMiner is fast, flexible, well-tested, and easily extensible to support input code in any common programming language. The tool <a href='https://doi.org/10.5281/zenodo.2595257'>https://doi.org/10.5281/zenodo.2595257</a>.</p>"
---