Triaging issues is a maintainers' duty. The goal is to keep the list of open issues concise, without duplicates, stale or unclear requests. This document will explain how triaging issues work on Dapr repositories.

## States

```text
Created ----------> Triaged
    |
    +------------->  Closed
```

### Created

An issue is created by a community members, it might include a label based on the template selected. For examples, the bug template automatically adds the `kind/bug` label.

### Triaged

An issue is considered triaged when a maintainer keeps the issue open and assigns the following labels:

* Priority: `p0`, `p1`, `p2` or `p3` - where a `p0` is a bug that requires a patch release (hotfix) while a `p2` is a nice to have. Priority `p3` is optional and it simply means an even lower priority than `p2` and maintainer might decide to close and add the `wontfix` label.
* Pinned: `pinned` or `triaged/resolved` - avoids bot to close it as stale.

Optionally, maintainer can add the following labels:

* Size: `size/xs`, `size/s`, `size/m`, `size/l`, `size/xl` - estimating the amount of work required.
* Area: `area/*` - indicating which areas of the code will probably be affected.
* Complexity: `good first issue` - indicating an easy issue for first time contributors.

### Closed

Issues can be immediately closed, before being triaged. For example, duplicate issues can be closed without adding a priority or being pinned.

# SLAs

## Triaging bugs

Issues containing `kind/bug` label (via template) are expected to be triaged within 5 days.

## Other issues

Other issues do not have an SLA to be triaged since some might spark healthy community discussions and maintainers should not put a deadline to those. If the issue is about a bug, then it should be prioritized as per the SLA above.