---
title: CPU usage on kubernetes
date: 2026-12-05
draft: false
tags:
  - go
  - kubernetes
---
# Problem Statement
From time to time, pods of a deployment scheduled on the same node experience higher cpu usage despite the same qps and request profile.
Normally, x qps cost each pod 2 cpu; for unknown reasons, the cpu usage spiked to 4.4, causing excessive cpu saturation and cross-service cpu contention. Leading to latency spike across the whole system.

# Analysis and Hypothesis 
# Reproduction and Experiments

# Conclusion


## Introduction
What happens when we don’t set cpu limit and gomaxprocs