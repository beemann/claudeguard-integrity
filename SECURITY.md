# Security policy

## Reporting a vulnerability

Report it privately, through
[GitHub's private vulnerability reporting](https://github.com/beemann/claudeguard-integrity/security/advisories/new),
not in a public issue. Say which version or commit you ran, the config and the tree
(or the smallest one that shows it), what the gate reported and what it should have
reported.

The project has one maintainer, so there is no guaranteed response time. The report
stays private in its advisory until a fix is released.

## Supported versions

Fixes go into the next release. Earlier releases are not patched.

## What counts as a vulnerability

The gate exists to report what review cannot see, so the failure that matters is a
green report that should not be green. Read the threat model in the
[README](README.md), under `purity-closure`, first: what it names as unclaimed is not
a vulnerability.

In scope, among others:

- a tree that breaks an active check in a way the README says the check covers, while
  the gate reports no finding: a spelling of a forbidden global that the allowlist
  mode lets through, a character or a file that `source-encoding` says it covers and
  does not report, a required literal that is gone from the code while
  `file-invariants` still finds it;
- an error, a crash or a target the gate cannot resolve that ends as OK instead of a
  finding (design rule 2, "never silently inert");
- the MCP server accepting a ruleset, a config or a tree from its caller;
- a way for a judged tree to make the gate write, reach the network or run code,
  other than through the config, which is code the repository's owner runs.

Out of scope, because the README already says so:

- reflection that never names a global, and a method on a value that reads the host;
- a spelling that the denylist mode misses: the README measures that gap and points a
  closure whose purity is load-bearing to the allowlist;
- someone with commit access who changes the config or the decision itself.
