---
status: Accepted
date: 2026-06-16
---

# Maintain Patched gLabels 3 For Batch Collation

## Context and Problem Statement

`glabels-3-batch` lacks the collate option exposed by the GTK GUI. For CSV
label workflows, collation is needed to generate pages where each page contains
labels of one type. On a sheet of four labels, that means using four copies and
collation, for example `-c 4 -a`.

The upstream PR for this was opened on 2018-11-27 as
[j-evins/glabels-gtk#45](https://github.com/j-evins/glabels-gtk/pull/45), but
it was never adopted because upstream work moved toward `glabels-qt` /
gLabels 4. Until gLabels 4 is stable and compatible with old `.glabels` files
created by GTK gLabels 3, this patched package remains necessary.

## Considered Options

- Use unmodified Ubuntu gLabels 3.
- Move batch workflows to gLabels 4.
- Maintain a minimal patched Ubuntu gLabels 3 package.

## Decision Outcome

Chosen option: "Maintain a minimal patched Ubuntu gLabels 3 package", because
it keeps existing `.glabels` files and CSV batch workflows working on Ubuntu
22.04 while avoiding a larger fork.

### Consequences

- [+] Batch users get `glabels-3-batch --collate` / `-a`.
- [+] The package stays close to Ubuntu `3.4.1-3`.
- [-] This repo owns a small compatibility package until gLabels 4 can replace
  it safely.
