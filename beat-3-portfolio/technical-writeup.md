# Creating a Local Bruno API Collection for ScamShield

## Overview

I contributed to the ScamShield API project by working on Issue #263, which requested a secret-free Bruno collection for testing the API locally. I created example requests and a mock server so developers could test the API without real credentials or access to the live service. My contribution was submitted through [PR #379](https://github.com/ashrafee-dev/scamshield-api/pull/379), which was approved and merged.

## What happened

### Planning the Contribution

I evaluated Issue #263 using issue-scout to see if it was a manageable contribution. I provided the issue directly to the tool, and it returned an ACCEPT verdict. I then used plan-check to review my implementation plan. Its first review rejected the plan because the testing steps were not specific enough.

**Initial plan-check review:**

> Verdict: reject. The Test plan check fails, and every other required check passes.

The review pointed out that my testing step did not include an exact command, expected results, or a clear pass/fail signal. It also identified missing checks for credentials and the collection's endpoints.

I revised my plan to include the specific endpoints, expected status codes, commands, audio fixture, and credential checks. The next review accepted the plan.

**Revised plan-check review:**

> - **Test plan: pass.**
>   - **Observable outcome:** The plan gives exact commands and expected results: 200 for the four endpoints, 401 for the invalid token, all assertions passing and exit 0.

This helped me make my implementation plan more specific before starting the actual development.

### Building the contribution

I created a Bruno collection with requests for the health, readiness, text, and audio endpoints, along with a request that tests an invalid token. I also built a local mock server that returns fixed responses, allowing developers to test the requests without real credentials or access to the live API.

During development, I caught an issue while reviewing the implementation: the mock server was reading request bodies before checking authentication. I changed it to check the token first and immediately reject unauthorized requests.

**Evidence of the fix:**

```python
# Check the token from the headers alone, before touching the body.
if not has_valid_token(self.headers.get("Authorization", "")):
    self._reject(401, {"detail": "Invalid or missing bearer token"},
                 {"WWW-Authenticate": "Bearer"})
    return
self._discard_body()
self._send_json(200, ASSESSMENT)
```

### Testing and submitting the contribution

I tested the mock server with three unit tests and ran the Bruno collection against the local environment. The three unit tests passed, although I did not save the original terminal output.

**Bruno test results:**

> Requests: 5 (5 Passed)  
> Tests: 3/3  
> Assertions: 16/16

I also ran the repository's check script:

**Repository check results:**

> 55 passed, 1 warning  
> Your code has been rated at 10.00/10.

After testing, I submitted my work through PR #379. The maintainer approved the pull request, and it was merged on November 26, 2026, closing Issue #263.

## Limitations and what's next

The collection was tested against a local mock server rather than the live API. Since the mock returns fixed responses, it does not perform actual analysis or verify how the real API processes requests. It also does not simulate most error scenarios, such as unsupported audio formats, oversized requests, or rate limits.

If I continued working on this contribution, I would expand the mock to cover more error scenarios and add tests for them. I would also test the collection against a real API instance when access and the required environment are available.