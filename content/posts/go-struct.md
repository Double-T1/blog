---
title: Memory usage of go struct based on the sequnce of fields
date: 2026-11-26
draft: false
tags:
  - go
  - performance
---


# Overview
This is a PR review i got during work, where the sequnce of field placement affects the totla memory usage

```go
type ex1 struct {
    a int
    b string
    c int64
    d bool
    e *int
}
```

```go
type ex1 struct {
    a int
    d bool
    b string
    c int64
    e *int
}
```
