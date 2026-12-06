# How to contribute

This is the step-by-step guide for submitting a pull request to suru-edu.
[README.md](./README.md) explains what is evaluated and
[CONTRIBUTING.md](./CONTRIBUTING.md) holds the rules every PR is held to. Read
both once, then follow this page for each contribution.

You work in your own fork. You never push to this repository directly, and you
cannot: only the maintainer can merge.

## 0. One-time setup

You need a GitHub account, `git`, the [GitHub CLI](https://cli.github.com/)
(`gh auth login`), and a lab to test in (see [INSTALL.md](./INSTALL.md)).

Fork and clone in one step:

```bash
gh repo fork cybrd0ne/suru-edu --clone
cd suru-edu
git remote -v        # origin = your fork, upstream = cybrd0ne/suru-edu
```

Tell git who you are for this repository, and install the tools CI uses so you
can check your work before you push:

```bash
git config user.name  "Your Name"
git config user.email "your-github-noreply-address"   # GitHub, Settings, Emails
brew install shellcheck yq jq        # or: sudo apt install shellcheck jq
```

Use your GitHub noreply address, not a personal or university email. Commit
history on a public repository is permanent.

## 1. Find a problem and open an issue

Deploy the stack and look for something that is wrong. Good places to start:

- `tier1-perimeter/scripts/platforms/opnsense.sh`: search for `STUB` and `TODO`,
  deploy with `PLATFORM=opnsense`, and check what each stage really does on the
  firewall.
- The tests under each tier: run them, read what they do not cover.
- Detection gaps: a technique from MITRE ATT&CK that the Sigma, Suricata or Zeek
  content does not detect.

Before you write any fix, open an issue (use the template). Include:

- what you expected and what happened;
- exact steps to reproduce, with platform and version;
- evidence: command output, log lines, screenshots, with secrets and real
  public IPs removed.

Check the existing issues first. If someone already reported it, comment there
instead of opening a duplicate, and say you are working on it.

## 2. Create a branch

Start from an up-to-date `main`. Do this every time, not only the first time:

```bash
git switch main
git fetch upstream
git merge --ff-only upstream/main      # fast-forward only; fails loudly if your main has drifted
git push origin main
git switch -c fix/opnsense-unbound-revert
```

Branch names: `fix/<name>`, `feature/<name>` or `docs/<name>`. One branch per
problem. If you are working on three things, you have three branches and later
three PRs. Never work on your fork's `main`.

## 3. Make the change

- Touch only what the fix needs. Do not rename files, variables, containers or
  index names, and do not reformat lines you are not changing. Unrelated edits
  make a PR harder to review and lower its score.
- Add or update a test that fails without your change and passes with it. Look
  at the existing `tests/` directories for the pattern.
- Update the documentation in the same change: the tier `README.md`, the tier
  `docs/`, and `.env.example` for any new variable.
- Do not edit the root `README.md`, `CONTRIBUTING.md`, `SECURITY.md`,
  `HOW-TO-CONTRIBUTE.md` or anything under `.github/` in a code PR.

### Detection content

For a Sigma rule, Suricata signature or Zeek script, the PR must also contain:

- the threat and the MITRE ATT&CK tactic (`TA####`) and technique (`T####`);
- a positive sample that triggers it and a negative sample that does not;
- expected false positives and how an operator tunes them;
- ECS field names (the validators reject raw field paths).

## 4. Verify locally

Run what CI runs. A red CI is the most common reason a PR waits.

```bash
find . -name '*.sh' -print0 | xargs -0 shellcheck --severity=warning
bash tier2-telemetry/build/tests/test-render.sh --verbose
bash tier2-telemetry/sigma/validate-sigma-rules.sh
# plus the test you added, and any test next to the code you changed:
bash tier1-perimeter/scripts/lib/tests/<the-test>.sh
```

Then run the change itself against your lab and capture the evidence: the
command, its output before your change, and its output after.

## 5. Commit

Use [Conventional Commits](https://www.conventionalcommits.org/) and sign off
every commit (this adds a `Signed-off-by` line certifying you may contribute
the work under the MPL-2.0):

```bash
git add <the files you changed>      # not `git add -A`; check `git status` first
git diff --staged                    # read your own diff, look for secrets
git commit -s -m "fix(tier1): restore unbound drop-in on OPNsense revert"
```

The first line says what changed, in the imperative, with the tier in
parentheses. If the reason is not obvious, add a body that explains why.

## 6. Push and open the pull request

```bash
git push -u origin fix/opnsense-unbound-revert
gh pr create --repo cybrd0ne/suru-edu --base main \
  --title "fix(tier1): restore unbound drop-in on OPNsense revert" \
  --body-file .github/PULL_REQUEST_TEMPLATE.md
```

Then open the PR page and fill in every section of the template: problem, root
cause, change, evidence, tier, checklist and AI assistance. Link the issue with
`Fixes #<number>`. An empty Evidence section is the second most common reason a
PR is sent back.

Open it as a **draft** (`--draft`) if you want feedback before it is ready.
Mark it ready for review when it is.

## 7. What happens next

1. CI does not start by itself. Because your PR comes from a fork, the
   maintainer approves the run first. Do not ask for this repeatedly; it
   happens when the PR is ready for review.
2. CI must be green: `Lint`, `Go test & vet`, `gosec (Go SAST)` and `Scan`.
   If one fails, open the run, read the log, fix it, push again.
3. The maintainer reviews. Answer every comment with a change or with an
   argument. Do not resolve a thread yourself unless the comment is addressed.
4. If `main` moved while your PR was open, update your branch:

   ```bash
   git fetch upstream
   git rebase upstream/main
   git push --force-with-lease origin fix/opnsense-unbound-revert
   ```

   Force-pushing to your own fork branch is fine. It is blocked only on this
   repository's `main`.
5. A pushed change dismisses the earlier approval, so a new push after approval
   needs a new review. Push only what is needed.
6. The PR is squash-merged and your branch can be deleted. A declined PR stays
   visible and is still evaluated.

## Common mistakes

- Working on `main` of the fork instead of a branch.
- Several unrelated fixes in one PR, or one fix split into several PRs.
- No evidence, or evidence that shows only the "after".
- A fix without a test, when a test was possible.
- Changing documentation in a separate PR from the code it describes.
- Committing a `.env` file, a key, a real public IP or an internal hostname.
  If it happens, stop, do not just delete it in the next commit (history keeps
  it), and report it to the maintainer so the credential can be rotated.
- Using an AI assistant and not being able to explain the result. State where
  you used one in the PR, and be ready to explain every line.

## Reporting a security problem

Do not open a public issue or PR for a vulnerability in this software or in the
repository controls. Follow [SECURITY.md](./SECURITY.md).
