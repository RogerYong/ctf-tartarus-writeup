# Tartarus — Web / Client-Side Writeup

**Category:** Client-Side Security · **Difficulty:** Medium

## Challenge

Heracles, a hacker group, runs an internal-only site **Tartarus** for posting
illegal bounties. We found the site's entry point and an anonymous account
`anonymous:R4wiZuEJ3UGvxrr`. The entry looks neglected and, notably, is served
over plain **HTTP**. Yet no matter how we fill in the credentials, login never
succeeds. Find the correct way in.

## Root Cause

The session cookie is issued with the **`Secure`** attribute. A `Secure` cookie
is only sent by the browser over HTTPS. Because the site runs over plain HTTP,
the browser accepts the `Set-Cookie` on login but **refuses to send it back** on
subsequent requests. Result: the server says "login success", but every page
afterwards is unauthenticated.

The fix the challenge wants you to find: get the session cookie to actually
travel over the HTTP connection.

## Solution 1 — Replay with the cookie manually

1. Log in with `anonymous:R4wiZuEJ3UGvxrr`. It reports success but the page
   shows "unauthenticated".
2. Capture the login request/response (Burp, or DevTools → Network). The
   response `Set-Cookie` header sets a `session` JWT with the `Secure`
   attribute — which is why the browser dropped it over HTTP.
3. Take that `session` value and send it yourself: either paste it into the
   browser's cookie store (DevTools → Application → Cookies), or replay a raw
   request with `Cookie: session=<jwt>`. The browser/tooling doesn't enforce
   `Secure` on a manually-set cookie.
4. Now authenticated, go to **Personal Center → My Message** to read the flag.

```
flag{6cd46e364d7db53ccbc6029c92540bfad3262df41272000f3195f786}
```

## Solution 2 — Strip `Secure` via the hidden `/console`

1. Read the login page source. It reveals a hidden admin entry: **`/console`**,
   an nginx-config editor.
2. `/console` shows the live nginx config. Remove the directive that adds the
   `Secure` attribute to the session cookie, and save.
3. Log in normally with the same credentials — the cookie now rides the HTTP
   connection and authentication sticks.

## Takeaway

`Secure` is the *correct* hardening for a cookie — the real bug is serving the
site over HTTP at all. The intended lesson: a key cookie without proper
transport protection (or, inversely, a `Secure` cookie on an HTTP origin) breaks
the auth flow and, over HTTP, is trivially sniffable in transit. Serve auth over
HTTPS and set `Secure` + `HttpOnly` together.
