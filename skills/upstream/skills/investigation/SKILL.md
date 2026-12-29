---
name: investigation
description: "Find out whether an upstream project already knows about a defect you hit in its software, what causes it, and whether it is the project's to fix. Read-only: ends with a verdict and drafts, files nothing. Use when third-party software misbehaves and the workaround on your side is not the real fix, or when asked whether something is a known upstream bug."
argument-hint: "[what misbehaves, in which software and version]"
---

# Is it upstream's bug, and do they know?

Ends with one of four verdicts: **known**, **new**, **ours** (our configuration), **undecided**. Nothing public is created here; `/upstream:bug` does that.

Subject: $ARGUMENTS

## Step 1: write the facts down

Before searching, state in a few lines:

- the exact versions of everything involved (application, chart, embedded components);
- what was expected, and what document or file promises it;
- what happens, as command output;
- the hypothesis about the cause, marked as a hypothesis.

Take these from the running system. A config file says what was asked for, a socket list or a log says what happened, and the defect is often the gap between the two.

**Strip private data now**, not at the draft: company, people, hosts, clusters, namespaces of your own. These facts go into search queries and into other agents' prompts, and a query is already a publication.

## Step 2: investigate in parallel

Give each question to its own sub-agent, with the facts and nothing about which answer you hope for. All are read-only.

1. **Do they know?** Open and closed issues, pull requests, commits, discussions, release notes, documentation. Search by symptom, by the identifiers in the config, and by the error text. Look at the default branch and at releases newer than yours: a fix may exist without an issue. Near matches are listed with the reason they are or are not the same problem.
2. **What is the cause?** The source at the version in use, then a minimal reproduction outside your environment, from public images only. Test the candidate fixes in the same reproduction. No container runtime at hand? Say that nothing was reproduced; do not present a source reading as a test.
3. **What does the project accept?** `CONTRIBUTING`, issue and pull request templates, CLA or DCO, AI policy, security policy. Then practice: what happened to the last ten or so outside pull requests, and did those without a triaged issue get merged?

When the defect sits in an embedded component, ask question 2 about both: the component may behave as documented while the product configures it wrongly. The issue belongs to whoever has to change something.

## Step 3: judge

One fresh agent, or you, checks the answers instead of merging them:

- reopen every source that carries the decision;
- run a separate duplicate search with different words;
- separate what was reproduced from what was read and what was inferred;
- treat a proposed fix as a hypothesis until it has run. Start the software the way its own entrypoint does, and check the effective state (merged config, sockets), not only that it starts: an override in the wrong place is ignored without an error;
- when a test contradicts the source, suspect the test first, and check that the input reached the process;
- name the repository that owns the fix, and check that the file to change is public there.

"No issue found" means the searches found none. Say which ones were run.

## Step 4: report

- the verdict, with a link when the defect is known;
- the cause, and whether it was reproduced, read in the source, or inferred;
- the workaround, and what to undo once upstream fixes it;
- whether a pull request before triage is acceptable, with the rule or precedent that says so;
- for **new**: a draft issue in the project's template.

A defect that looks like a vulnerability stops here. It goes through the project's security policy, never into a public issue.
