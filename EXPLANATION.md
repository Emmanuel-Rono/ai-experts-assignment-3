# EXPLANATION.md

## What was the bug?

In `Client.request()`, the condition that decides whether to refresh the OAuth2 token was:

```python
if not self.oauth2_token or (
    isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired
):
```

When `oauth2_token` is a **plain dict** (e.g. `{"access_token": "stale", "expires_at": 0}`), this condition evaluates to `False`: a non-empty dict is truthy, so `not self.oauth2_token` is `False`, and `isinstance(..., OAuth2Token)` is also `False`, so the whole expression short-circuits to `False`. No refresh happens. Then the second guard `if isinstance(self.oauth2_token, OAuth2Token)` is also `False`, so no `Authorization` header is set. The request goes out **unauthenticated**.

## Why did it happen?

The type annotation `Union[OAuth2Token, Dict[str, Any], None]` signals that a dict is a legitimate intermediate state (e.g. a token loaded from raw JSON before hydration). The refresh logic, however, only handled two cases: `None` and an expired `OAuth2Token`. It silently ignored any other type, treating it as a valid token when it isn't.

## Why does your fix solve it?

The one-line replacement:

```python
if not isinstance(self.oauth2_token, OAuth2Token) or self.oauth2_token.expired:
```

flips the logic: instead of checking for known-bad states, it asserts the **only safe state** — a properly typed, non-expired `OAuth2Token`. Anything else (None, dict, other) triggers a refresh, which always produces a valid `OAuth2Token` and sets the header correctly.

## One edge case the tests still don't cover

A **concurrent / re-entrant refresh**: if two threads call `request(..., api=True)` simultaneously when the token is stale, both will pass the condition and call `refresh_oauth2()`. The second call overwrites the token set by the first. In production this could cause a redundant token exchange or, with a real HTTP refresh, two network round-trips. The fix does not address thread safety, and no test exercises parallel calls.