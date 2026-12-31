---
name: bug
description: "Report a confirmed defect to an upstream project: file the issue in the project's own form, or add to the existing one, and open a pull request when the project's rules allow it before maintainers triage. Publishes under the user's account. Use after /upstream:investigation, or when asked to file an upstream issue or send the fix upstream."
argument-hint: "[verdict or draft from the investigation]"
---

# Report the defect upstream

Input: $ARGUMENTS

Everything here is public and under the user's name, and a deleted issue stays in inboxes. A request to report this defect authorises the issue, and the pull request if it was asked for. Without such a request, show the text and wait.

## Step 1: check that it is ready

Run `/upstream:investigation` first if any of these is missing:

- a duplicate search, repeated now if the last one is not from today;
- a cause that is reproduced or read in the source, or is openly marked as unconfirmed;
- the project's rules: templates, CLA or DCO, AI policy.

Already known? Do not open a second issue. Add a comment only if it brings something new (another version, a reproduction, a cause); otherwise a reaction on the issue is enough.

A possible vulnerability goes through the project's security policy, not here.

## Step 2: file the issue

- Use the project's template and keep its headings. A form template that the API cannot fill is reproduced field by field in the body.
- Tick only the checkboxes that are true. Leave the others open and say why in one line.
- One defect per issue. The title names the behaviour, not the feeling about it.
- Order: what happens, steps to reproduce with public artifacts only, expected, versions, cause, suggested fix.
- Mark what is inferred. A wrong cause stated as fact costs the maintainer more than no cause.
- Keep it short. A maintainer should see the defect in the first two sentences.
- Read the final text once only for private data: company, people, hosts, clusters, tokens, internal links, log lines.
- Follow the project's AI policy. If it requires disclosure, disclose in its form; if it says nothing, add no banner, and never deny it when asked.

After creating, open the issue and check that it rendered and which labels it got.

## Step 3: decide on the pull request

Open one before triage only when all of these hold:

- the rules do not ask for an accepted issue first, and recent outside pull requests without one were merged;
- the fix is small, its files are public, and there is one obvious way to do it;
- the fix was run against the released artifact, started the way the project starts it, not only written or rendered;
- the user can sign what is asked. A CLA is a legal act: stop and hand it to the user.

If one fails, offer the fix in the issue in one sentence and stop. An unwanted pull request costs a maintainer more than a good issue.

## Step 4: open the pull request

- Fork, unless the user has push access; branch from the branch the project targets.
- Clone outside the directories that carry an employer's git identity. An `includeIf` on the path sets name, email and signing key together, and overriding the email alone leaves a commit signed by the wrong key. If a clone is in the wrong place, move it instead of overriding fields.
- Before the first push, check `git log -1 --format='%an <%ae> %GK'` and that the signing key is on the user's hosting account (`gh api users/<login>/ssh_signing_keys`). After the push, `gh api repos/<owner>/<repo>/commits/<sha> --jq .commit.verification` has to say `verified: true`. A valid local signature (`%G?` is `G`) does not prove that. If it is not verified, look for the user's registered key first and sign again before reporting.
- Change only what the defect needs, in the style of the surrounding code. Run the project's own checks and tests.
- Follow the project's commit rules, sign-off included when it uses DCO.
- Fill in its template honestly: what was tested, what was not, and what the fix depends on. Link the issue.
- Watch the first CI run. Fix what the change broke, and name what was failing before it.

## Step 5: close the loop at home

- Put the issue link next to the local workaround (a code comment, a ticket), with what to remove once it is fixed.
- Report the links, what was reproduced, and what was not checked.
- Answering maintainers later is the user's conversation: draft replies, do not send them unasked.
- Delete the fork once the pull request is merged and nothing in it is unpushed.
