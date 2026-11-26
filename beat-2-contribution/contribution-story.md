# Contribution: [Add a Secret-Free Bruno API collection]

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** [Jair Villeda Martinez]
**GitHub Username:** [JairVilleda]
**Issue:** https://github.com/ashrafee-dev/scamshield-api/issues/263 
**Pull Request:** [GitHub PR link, once opened]

One repository, built across units 5 to 8, telling the whole story of your real
contribution. Fill it as you work, not at the end — the sections below ask for evidence that
is far easier to write down as it happens than to reconstruct in the last weekend.

Contribution Number stays `[1]` unless you make more than one contribution this term; it
just numbers them.

---

## Toolkit

Every story section below, from Why I Chose This Issue through Pull
Request, ends with a Toolkit block: which tool did that phase's work
and how you used it, what it produced, what difficulties or
shortcomings it presented, and what you changed or would change
because of them. Together the blocks are the thread the rubric's
Toolkit points read, and they are the raw material for your unit-9
portfolio, so keep them current as you work rather than
reconstructing them later.

A Toolkit block looks like this (copy it into each story section and
fill it there):

```text
**Toolkit**

- Tool: [which tool did this phase's work, and how you used it]
- What it produced: [described in a sentence or a short excerpt]
- Difficulties: [what fought you or fell short, or "none met"]
- What changed: [the patch, revision, or workaround, what you would
  update, or "nothing"]
```

This section also keeps one short dated entry per week of tool work,
starting below: what you built or changed that week, what broke, and
what you changed because of it. The blocks tell the story where it
happened; these entries are the toolkit's own timeline.

All four entries are graded. Keep every heading below, and fill each
one in the week it belongs to.

**Unit 5: [Built and refined the issue-scout tool to find and evaluate beginner-friendly issues]**

I updated the scout's search strategy, scope, and rubric to better match my interests in Python, backend development, and APIs. The first scan found some issues that looked suitable but had hidden blockers, and the search results were sometimes repetitive. I refined the rubric to better identify issues with clear requirements and manageable scope, and adjusted the search strategy to find more relevant results. The updated scout accepted ScamShield API issue #263, which was also approved by CodePath staff.

**Unit 6: [Installed the voice guard and created repository-specific memory for the contribution]**

I installed and configured the voice guard in Claude Code to check issue comments before posting and tested that it correctly stopped an unsupported command format. I also created a CLAUDE.local.md file using the repository's AGENTS.md and CONTRIBUTING.md instructions, along with findings from a scoped review of the API and its documentation. One thing I initially missed was excluding the local memory file from Git, which appeared as an untracked file. I fixed this by adding it to .git/info/exclude and verified that Git now ignores it.

**Unit 7: [Configured the ship-gate and verified contribution readiness]**

I installed and configured the ship-gate hook and created a ship manifest to document the contribution's requirements and verification steps. I ran the gate on my branch, and it correctly blocked an attempted pull request command that lacked the required title and body-file arguments. This helped verify that the gate was enforcing the expected PR workflow before I moved on to opening the pull request.

**Unit 8: [one line on the tool work]**

[2-4 sentences: the PR-monitor and your playbook. What it read, what it
drafted, what you did with the draft.]

---

## Why I Chose This Issue

I initially searched for beginner-friendly Python issues using the AI301 Issue Selection site, but many of the issues I found were already claimed or had existing pull requests. I then used my issue-scout tool to search for issues related to Python, backend development, APIs, and databases. The first scan found several issues that looked suitable but had hidden blockers, such as unclear requirements, large changes, or missing dependencies. After reviewing the results, I improved the rubric's scope check and adjusted the search strategy to find more relevant issues. I eventually found ScamShield API issue #263, which asks for a secret-free Bruno API collection. My scout gave it an ACCEPT verdict, with all five required checks passing, and rated it straightforward. CodePath staff also approved this issue even though it was not listed on the Issue Selection site.

I chose this issue because it matches my interest in backend development and APIs while giving me an opportunity to learn more about API testing and documentation using Bruno. It contains the labels "help wanted", "good first issue", and "difficulty:beginner", which gave me the confidence to choose this as my first real open-source contribution. Overall, the scout was helpful but the first scan showed that some issues could appear beginner-friendly while still having hidden blockers. Updating the scope check helped address this by separating unclear tasks from issues that have open design decisions. Evaluating ScamShield #263 separately also showed that the scout could assess an issue outside its original search results. I still need to gain experience with an actual contribution to see how well the tool supports the entire process.

Claim comment: https://github.com/ashrafee-dev/scamshield-api/issues/263#issuecomment-6715205662

**Toolkit**

- Tool: issue-scout, using its search strategy and evaluation rubric to find and assess beginner-friendly issues.
- What it produced: The updated scout accepted ScamShield API issue #263, passing all five required checks and identifying it as a straightforward contribution.
- Difficulties: The first scan returned some issues with hidden blockers, including unclear requirements, large changes, or missing dependencies. Some search results were also repetitive.
- What changed: I refined the rubric's scope check and adjusted the search strategy to find more relevant issues and better identify hidden blockers.

---

## Understanding the Issue

**Problem Description**

Issue #263 requests a secret-free Bruno API collection for the ScamShield API repository. Currently, the repository does not include the requested collection, making it less convenient for developers to explore and test the API using Bruno. The goal is to provide a ready-to-use collection without including sensitive credentials or secrets.

**Expected Behavior**

The repository should include a Bruno collection under examples/bruno-collection/ that allows developers to send requests to the ScamShield API and test its available endpoints. The collection should include the necessary request configurations and examples without exposing API keys, passwords, tokens, or other sensitive information.

**Current Behavior**

The current repository does not contain the requested examples/bruno-collection/ directory or a Bruno API collection. My inspection of the repository also found no matching Bruno-related pull requests or commit messages. As a result, developers do not currently have the requested ready-to-use Bruno collection available in the repository.

**Affected Components**

- examples/bruno-collection/: the directory where the Bruno collection should be added.
- API endpoints defined in app/main.py: the collection should contain requests for the available API endpoints.
- API documentation in README.md: provides information about the API and its available endpoints.
- Authentication and configuration: requests must use safe configuration without exposing secrets or credentials.

**Toolkit**
- Tool: Claude Code and the ScamShield API repository's source code, README, deployment documentation, and tests.
- What it produced: A breakdown of the issue's requirements, expected behavior, current repository state, and the API components relevant to creating the Bruno collection.
- Difficulties: The issue involves a missing feature rather than an existing bug. The maintainer approved an offline mock server as the preferred approach, allowing the contribution to remain limited to the example collection without production API changes.
- What changed: I clarified the scope of the contribution and identified the API endpoints, documentation, collection directory, and configuration requirements involved. No source code or project files were changed.

---

## Reproduction Process

**Environment Setup**

- Repository: ashrafee-dev/scamshield-api
- Operating system: macOS 27.0.1 (Build 26A434)
- Git: 2.53.0
- GitHub CLI: 2.103.0
- Branch: main
- Starting commit: c05a0ece38a3d8081da9ecd68c680685862aa7c8
- Initial state: Clean working tree.

I cloned the repository and inspected it from the root directory while on the main branch. No additional dependencies or environment setup were needed because this issue concerns adding a Bruno collection rather than fixing an existing runtime bug. I did not run the API or install Bruno during reproduction.

**Steps to Reproduce**

Starting from the root of the cloned repository on main at commit c05a0ec:

1. Run git status --short and git rev-parse HEAD to verify that the working tree is clean and confirm the starting commit.
2. Run git ls-tree --name-only HEAD examples/ to check whether the examples/ directory exists in the current commit. The command returned no output.
3. Run gh pr list --repo ashrafee-dev/scamshield-api --state all --search "bruno" to search for existing Bruno-related pull requests. No matching pull requests were found.
4. Run git fetch --all, followed by git log --all --oneline --grep="bruno" -i to search the available Git history for previous Bruno-related work. No matching commits were found.

Observed result: The requested examples/bruno-collection/ directory was absent from the current main branch. No matching Bruno-related pull requests or commit messages were found.

**Reproduction Evidence**

- **Commit showing reproduction:** none. No changes were made, so there is no reproduction commit. The repository was inspected at commit c05a0ece38a3d8081da9ecd68c680685862aa7c8.
- **Screenshots/logs:** No screenshots were taken. Relevant terminal results included an empty output for git ls-tree --name-only HEAD examples/, no matching Bruno pull requests, and no matching Bruno commit messages.
- **My findings:** The requested examples/bruno-collection/ directory is absent from the checked version of the repository. I also found no matching Bruno-related pull requests or commit messages. This supports the issue's description as a missing-feature request rather than a runtime bug. I did not run the API or send endpoint requests. I reviewed the health and readiness implementation through the source code, documentation, and tests only.

**Toolkit**

- Tool: macOS Terminal, Git, GitHub CLI, and Claude Code.
- What it produced: Repository status, commit information, directory inspection results, and searches for Bruno-related pull requests and commits. Claude Code helped inspect the source code, documentation, and tests.
- Difficulties: Since this is a missing-feature issue, there was no existing Bruno collection or runtime bug to reproduce. I also did not run the API or send requests to its endpoints.
- What changed: I confirmed that the requested Bruno collection was absent from the checked repository version and documented the evidence. No source code or project files were changed.

---

## Solution Approach

**Analysis**

The repository does not currently include an importable Bruno collection, so contributors must configure API requests themselves. The issue asks for a reusable collection that keeps credentials out of the repository and makes local API testing easier.

I reviewed the source code to confirm the four endpoints:

- `GET /health`: No authentication or request body. Returns HTTP 200 with `{"status": "ok"}`.
- `GET /ready`: No authentication or request body. Returns HTTP 200 with `{"status": "ready"}`, or 503 if Redis is unavailable.
- `POST /text`: Requires bearer authentication and a JSON body containing `body`. Returns a response with `label`, `score`, `certainty`, and `reason`.
- `POST /audio`: Requires bearer authentication and a multipart upload using the `file` field. Returns the same response structure.

The `/ready` endpoint is implemented in `app/main.py` but is absent from the OpenAPI schema, so I will use the source code as the reference for its behavior.

The maintainer approved a small offline Python mock server using only the standard library, with no production API changes, additional dependencies, or Docker setup.

**Proposed Solution**

I will create `examples/bruno-collection/` containing an importable Bruno collection with requests for all four endpoints and an invalid-token example. The collection will use a local environment with a placeholder `SCAMSHIELD_API_KEY` and a base URL of `http://127.0.0.1:8000`. No real API credentials will be committed or required for offline testing. If live credentials are ever needed, they must remain in an untracked, gitignored file or secret variable.

I will also add `mock_server.py`, using Python's standard library, to return fixed offline responses. Successful requests will receive HTTP 200, while requests to `/text` or `/audio` with a missing or invalid bearer token will receive HTTP 401. The mock will not call external services or store uploaded audio.

The collection will use the existing `tests/test_audio.m4a` fixture. A README will explain how to start the mock server, import the collection, and run the requests.

**Implementation Plan**

1. Recheck `app/main.py`, `app/api/analyze.py`, `app/models/response.py`, and the text and audio reference documentation to confirm the request formats and response fields.

2. Create `examples/bruno-collection/` with:
   - `bruno.json` and a `local` environment.
   - Bruno request files for `/health`, `/ready`, `/text`, `/audio`, and invalid-token `/text`.
   - A placeholder `SCAMSHIELD_API_KEY` and local mock-server base URL.
   - The existing `tests/test_audio.m4a` fixture as the audio upload source.

   Verify that Bruno resolves the audio fixture path correctly from the collection.

3. Add `mock_server.py` using Python's `http.server` and `json` modules. It will listen on `127.0.0.1:8000`, return fixed responses matching the documented response structure, and provide HTTP 401 for missing or invalid bearer tokens on protected endpoints.

4. Add `README.md` with the exact commands and instructions for starting the mock server and running the collection.

5. Verify the collection using two terminals:

   Start the mock server from the repository root:

   `python3 examples/bruno-collection/mock_server.py`

   Run the collection from its root in a second terminal:

   `cd examples/bruno-collection`

   `bru run -r --env local`

   Expected results:
   - `/health` and `/ready` return HTTP 200 without authentication.
   - `/text` and `/audio` return HTTP 200 with the expected response fields and types.
   - The invalid-token `/text` request returns HTTP 401.
   - All Bruno assertions pass and the command exits successfully.
   - The collection works using the placeholder token without a real `SCAMSHIELD_API_KEY` in the shell.
   - The collection does not contact the real `/text` or `/audio` endpoints or use external model services.

6. Check the changes and repository requirements:

   - Run `git diff --check` and `git diff --cached --check`; both should be clean.
   - Run `bash scripts/check.sh`; tests and lint should pass.
   - Run `git status --short` and inspect all tracked and untracked files to confirm the changes stay within `examples/bruno-collection/`.
   - Check the committed environment value with `grep -n "SCAMSHIELD_API_KEY" examples/bruno-collection/environments/local.bru` and confirm it is empty or a fake placeholder.
   - Review credential-related matches using `grep -rniE "bearer|api[_-]?key|token|secret" examples/bruno-collection` and confirm no real credentials are present.
   - Confirm no `.env`, generated results, or other local files are staged.

   I will record the commands actually run and any checks that could not be completed in the PR description.

## Risks and Assumptions

- `/ready` is not included in the OpenAPI schema. The mock will reproduce its successful 200 response, not the Redis-unavailable 503 condition.
- The real API has a limit of 10 requests per 60 seconds per token. The offline mock avoids consuming this quota, but contributors using a real server could encounter HTTP 429.
- Fixed mock responses may drift from the real API. Assertions will therefore check status codes and response field names and types rather than specific model-generated labels.
- The Bruno audio fixture path and CLI environment selection still need to be verified during implementation.
- I will not run the collection against a real or production API instance.

No major deviations from the approved implementation plan occurred. I followed the planned approach of creating a Bruno collection with a local mock server and keeping the contribution limited to the example directory without production API or Docker changes. I added focused unit tests for the mock server to verify authentication behavior and handling of unauthorized requests with large bodies.

**Toolkit**

- Tool: Claude Code with the plan-check tool
- What it produced:  Reviewed my plan.md and plan-comment.md and returned an ACCEPT verdict
- Difficulties: The /ready endpoint was not listed in the OpenAPI schema, so I had to verify its implementation directly in app/main.py
- What changed: I clarified the endpoint behavior and implementation details in my plan based on the review.

---

## Testing Strategy

I verified the contribution by checking that the Bruno collection was missing from the original `main` branch and then running the completed collection and project checks on my feature branch.

Before the fix: The original reproduction showed that `examples/` was absent from the repository. Searches for existing Bruno-related pull requests and commits also returned no matches.

After the fix: I ran the five Bruno requests against the local mock server. All five requests passed, including the public health and readiness endpoints, authenticated text and audio requests, and the invalid-token request. Bruno reported 3 tests and 16 assertions passing.

**Automated tests:** I ran the mock server's Python unit tests:

```bash
python3 -m unittest discover -s examples/bruno-collection -p "test_*.py"
```

Result: 3 tests passed.

**Full project checks:** I ran:

```bash
bash scripts/check.sh
```

Results:
- Pytest: 55 passed, 0 failed.
- Pylint: 10.00/10.
- One Starlette deprecation warning appeared during testing.

The Bruno requests were tested against the local mock server, not the production API. This verifies the collection's request configuration and the mock server's behavior without requiring production credentials or external services.

**Toolkit**

- Tool: Bruno CLI, Python unittest, macOS Terminal, Git, and Claude Code.
- What it produced: Test results for five Bruno requests, three mock server unit tests, and the full project checks.
- Difficulties: Testing endpoints without production credentials or relying on external services.
- What changed: I used a local mock server with a placeholder token and fixed responses to test the collection offline.

---

## Implementation Notes

[A running log, added to as you work. Date each entry. What you
built, decisions you made when you made them, wrong turns included.]

**[11/13/26]**

The maintainer confirmed my approach and that no Docker setup or production API changes are necessary.

**[11/16/26] – Bruno Collection Setup**

I created the Bruno collection structure under `examples/bruno-collection/`. I added requests for the health, readiness, text analysis, audio analysis, and invalid-token endpoints. I also configured a local environment with a placeholder API token so the collection would not require real credentials.

**[11/17/26] – Local Mock Server**

I implemented a lightweight Python mock server using the standard library. The server provides local responses for the Bruno requests without connecting to the production API. I added authentication behavior for the protected endpoints, including successful responses for the placeholder token and 401 responses for missing or invalid tokens. The health and readiness endpoints remain publicly accessible.

**[11/17/26] – Automated Testing and Security Checks**

I added unit tests for the mock server to verify successful authentication, rejected requests with missing or invalid tokens, and unauthorized requests with large bodies. One important detail was ensuring that unauthorized requests are rejected before the server attempts to consume the request body. This helps demonstrate that the mock server handles authentication safely.

**[11/17/26] – Collection and Project Verification**

I ran the Bruno collection against the local mock server and verified that all five requests passed, along with all three tests and 16 assertions. I also ran the focused mock server tests and the project's full check script. All 55 project tests passed, and Pylint reported a score of 10.00/10. I confirmed that the implementation required no production API or Docker changes.

**Toolkit**

- Tool: Claude Code, Python unittest, Bruno CLI, and the project's check script.
- What it produced: A Bruno API collection, local Python mock server, and automated tests.
- Difficulties: Making the collection testable without production credentials or Docker.
- What changed: Used a local mock server with a placeholder token and fixed responses to keep testing offline.

---

## Pull Request

**PR Link**: [GitHub PR URL when opened]
**PR Description**: [what the PR says; much of the content above adapts into it]
**Maintainer Feedback**:
[Date]: [feedback received, or "none yet"; silence is a normal state and costs you nothing]
[Date]: [how you addressed it]
**Status**:  [Awaiting review / Iterating / Merged / Closed. The status is a fact you record, never a grade: the PR is graded as opened.]

**Toolkit**
- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Learnings and Reflections

**Technical Skills Gained**

[What you learned technically, named concretely.]

**Challenges Overcome**

[What was hard and how you solved it; point at the real events, the Toolkit blocks above are full of them.]

**What I'd Do Differently Next Time**

[Reflection on your process.]

---

## Resources Used

[What actually helped, not a reading list. List things this story
already shows you using: the doc you followed to set the environment
up, the thread that explained the bug, the person who answered you.
One real entry beats ten plausible ones.]

- [Link to documentation that helped]
- [Discussion, issue, or post that helped]