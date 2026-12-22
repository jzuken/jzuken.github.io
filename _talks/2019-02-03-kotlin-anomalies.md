---
title: "Code anomalies in Kotlin programs"
description: 'Recording of my talk at FOSDEM''19 in Brussels on finding unusual Kotlin code and how it helps the developers of the language.'
collection: talks
type: "Talk"
permalink: /talks/2019-02-03-kotlin-anomalies
venue: "FOSDEM'19"
date: 2019-02-03
location: "Brussels, Belgium"
video: 'https://www.youtube.com/watch?v=OFsRpmXnf4s'
abstract: 'This talk discusses code anomalies — code fragments that are written in some way that is not typical for the programming language community. Such code fragments are useful for language creators as performance tests, or they could provide insights on how to improve the language. With Kotlin as the target language, we discuss how the task of detecting code anomalies for a very large codebase could be solved using well-known anomaly detection techniques. We outline and discuss approaches to obtain code vector representation and to perform anomaly detection on such vectorized data. The talk highlights examples of such anomalies found in open source GitHub repositories.'
---