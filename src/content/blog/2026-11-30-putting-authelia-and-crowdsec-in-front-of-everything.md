---
title: 'Putting Authelia and CrowdSec in Front of Everything'
description: 'How Traefik, Authelia and CrowdSec work together on my home server: one login with a second factor for every app, and a bouncer that bans IPs based on what the logs say.'
date: 2026-11-30
tags: ['home-server', 'self-hosting', 'security', 'traefik', 'authelia', 'crowdsec']
series: 'Home Server'
draft: false
---

My home server runs more than twenty web apps.
Every one of them comes with its own idea of what a login should be.
Some have proper accounts with a second factor.
Some have a single password field and nothing else.
A few have no login at all, because their developers assumed they would only ever run on a private network.

Putting all of that on the internet and hoping each app gets security right is not a plan.
Especially in times of daily security incidents and vulnerabilities, thanks to LLM swarms and automated attacks.
So every request passes two gates before it reaches an app.
[Authelia](https://www.authelia.com/) makes sure the person is logged in with a second factor, and [CrowdSec](https://www.crowdsec.net/) bans IP addresses that behave like attackers.
Both plug into [Traefik](https://traefik.io/traefik/), the reverse proxy that already routes every request.

<figure>
  <img src="/images/memes/one-does-not-simply.jpg" alt="One Does Not Simply meme: Boromir from The Lord of the Rings, holding up his hand as he explains something." width="568" height="335" loading="lazy" />
  <figcaption>One does not simply put a password manager on the internet.</figcaption>
</figure>

## One chain for every route

Traefik has a concept called middlewares.
A middleware sits between the incoming request and the app and can change the request, block it or send it somewhere else.
You can group middlewares into a chain and give a route the whole chain at once.
This is what most of my routes use, with the names simplified a bit:

```yaml
http:
  middlewares:
    chain-authelia:
      chain:
        middlewares:
          - middlewares-source-check
          - middlewares-rate-limit
          - middlewares-crowdsec
          - middlewares-secure-headers
          - middlewares-authelia
```

The order matters.
Cheap checks come first, so a banned IP gets its 403 before Authelia does any work.
The source check refuses connections that did not come the way I expect them to.
The rate limit stops someone from hammering a route.
Then the CrowdSec bouncer, then the usual security headers like HSTS, and Authelia at the very end.

![A visitor reaches the Cloudflare proxy, then Traefik. Inside Traefik, every request passes a source check, a rate limit, the CrowdSec bouncer, security headers and Authelia forward auth before it reaches the app. CrowdSec reads the logs and hands its ban list to the bouncer.](/images/home-server-request-path.svg)

There is a second chain without the Authelia step, for apps that have to handle their own logins, for example because a mobile app talks to their API.
Every route in the repo uses one of these chains.
A router with no middleware at all would be reachable by anyone, so that rule is not optional.
Admin panels get neither chain.
They are only reachable from my home network, which is the best kind of login page: one that does not exist on the internet.

## Authelia: one login in front of everything

Authelia works with Traefik through a pattern called forward auth.
For every request to a protected app, Traefik first sends the request details to Authelia and waits for an answer.
If Authelia answers with a 200, the user has a valid session, and Traefik passes the request on, together with headers like `Remote-User` that tell the app who is logged in.
If not, Authelia answers with a redirect to its login portal, and the app never sees the request.

```yaml
middlewares-authelia:
  forwardAuth:
    address: http://authelia:9091/api/authz/forward-auth
    authResponseHeaders:
      - Remote-User
      - Remote-Groups
      - Remote-Email
      - Remote-Name
```

What Authelia demands is defined in its access control rules.
Mine start from `deny`, so anything I forget to configure is blocked instead of open.
After that, one catch-all rule covers every subdomain with `two_factor`:

```yaml
access_control:
  default_policy: 'deny'
  rules:
    - domain: 'auth.example.com'
      policy: 'bypass'
    - domain: '*.example.com'
      policy: 'two_factor'
```

The portal itself has to be reachable without a login, for obvious reasons.
Everything else needs a password and a second factor.
A new app on a new subdomain is covered from the first second, without me touching the Authelia config.

For the second factor, Authelia supports TOTP codes and WebAuthn, which means passkeys and hardware keys.
One thing to know before you set up WebAuthn: the passkeys are bound to the domain of the session cookie.
If that domain ever changes, every registered passkey stops working, and everyone in the family registers theirs again.
I wrote that down in a comment right next to the setting, because future me will not remember it.

Authelia can also be a full OpenID Connect provider, and I looked at it more than once.
For most apps, forward auth is simply less work, because a new app needs no Authelia config at all.
The price is that some apps show their own login page behind Authelia's, so you log in twice.
I can live with that for the few apps where it happens.

### Two configuration traps

The config lives in Git, and every secret arrives as an environment variable.
Authelia maps variables like `AUTHELIA_SESSION_SECRET` straight onto config keys, so the YAML file in the repo contains no secrets.

The first trap was in the password hashing settings.
My old config used Authelia's old flat format, where `memory: 256` meant 256 megabytes.
In the new format, the value is in kibibytes.
Copy `256` over as it is and you get 256 KiB, about a thousand times weaker hashing, and Authelia accepts it without a single warning.
The correct value is `262144`.

The second trap was about IP addresses.
Authelia locks out an IP after a few failed logins, so it has to know the real client IP.
It reads that from the leftmost entry in the `X-Forwarded-For` header, and it trusts the proxies in front of it to have cleaned up that header.
Cloudflare adds the visitor's IP to the end of `X-Forwarded-For` instead of replacing the header.
So an attacker could send their own `X-Forwarded-For` with a made-up address, Cloudflare would add the real one at the end, and Authelia would read the fake one.
A new fake IP for every guess, and the lockout never triggers.
The fix was a Cloudflare transform rule that removes the client's `X-Forwarded-For` before Cloudflare adds its own entry.
Authelia's [forwarded headers guide](https://www.authelia.com/integration/proxies/forwarded-headers/) describes exactly this, so read it before you rely on any IP-based rule.

## CrowdSec: the bouncer

Authelia protects the login.
It does nothing about someone scanning every route for `/.env` files or trying known exploits against an app.
That is CrowdSec's job.

CrowdSec has two parts.
The agent reads logs, runs them through parsers and scenarios, and decides which IPs to ban.
The bouncer enforces those decisions.
In my setup, the bouncer is a [Traefik plugin](https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin), and it runs in stream mode: it pulls the full ban list from CrowdSec at a regular interval instead of asking for every single request.
Banned IPs get a 403 from Traefik, whichever app they wanted.

The logs come from two places.
Traefik's access log covers every request to every app, which is what the generic scenarios for scans, path traversal, known CVEs and bad user agents need.
On top of that, CrowdSec reads the logs of apps that report failed logins, so it can catch brute force attempts against those apps directly.
It reads container logs through the same read-only Docker socket proxy that Traefik uses.
CrowdSec also pulls a community blocklist of IPs that other CrowdSec users have reported, so some attackers are banned before they ever reach my server.

One detail I had to fix along the way: my old Traefik config only logged errors, to keep the access log small.
That sounds reasonable until you realize that many attacks do not cause errors.
Every unauthenticated request to an app behind Authelia gets a redirect to the login page, and redirects were not logged.
So a scan against those routes was invisible to anything that reads logs.
Now Traefik logs everything, and logrotate keeps the size under control.

<figure>
  <img src="/images/memes/roll-safe.jpg" alt="Roll Safe meme: a man smiles and taps his temple with one finger." width="560" height="315" loading="lazy" />
  <figcaption>You can't brute-force a login page that already answers you with a 403.</figcaption>
</figure>

### Why not fail2ban

[fail2ban](https://github.com/fail2ban/fail2ban) is the classic tool for this, and it was the obvious first idea.
Two things ruled it out.
fail2ban bans with iptables rules on the host, and published Docker ports skip the normal input chain, so the bans don't apply to the containers without extra work.
And most of my traffic arrives through Cloudflare, so the source IP the host sees is a Cloudflare server.
An iptables ban would either block Cloudflare itself, which means every visitor, or nothing.
Banning inside Traefik avoids both problems, because Traefik knows the real client IP.

### The day my family would have been banned

CrowdSec ships with a scenario that detects crawlers: many different, non-static URLs from one IP in a short time.
That is also exactly what a photo library looks like when someone scrolls through it.
Every thumbnail has its own URL, and Jellyfin, Immich and Nextcloud load dozens per second.
Someone in my family scrolling through holiday photos would have looked like a bot.
I caught it while reading through the scenarios, not in production, which is the rare good version of this story.

The fix is a small whitelist parser that drops successful thumbnail and media requests from those apps before the scenarios see them.
Only successful ones.
Someone probing with made-up URLs gets 404s, and 404s still count.

## A side effect: dead services that look healthy

One problem showed up somewhere I did not expect it.
I monitor all services with Uptime Kuma, which sends a request to each one and checks the answer.
Behind Authelia, a service answers an unauthenticated request with a redirect to the login portal.
Uptime Kuma follows the redirect, gets a 200 from the portal, and reports the service as up.
Even when its container is stopped.

<figure>
  <img src="/images/memes/waiting-skeleton.jpg" alt="Waiting Skeleton meme: a skeleton sits on a park bench, as if it has been waiting for a very long time." width="298" height="403" loading="lazy" />
  <figcaption>Uptime Kuma, waiting for a service behind Authelia to report that it is down.</figcaption>
</figure>

The fix is mostly about being honest with myself.
Those monitors no longer follow redirects, and a 302 counts as healthy.
That proves Traefik and Authelia are working, not the app behind them.
It is less than I wanted, but at least the green dot no longer lies about what it measured.

## Was it worth it

The setup has a lot of parts, and every one of them took some reading.
But the result is simple to work with.
A new app gets a chain in its Traefik labels and is behind a second factor and the bouncer from the first deploy.
And when I look at `cscli decisions list` and see the IPs that tried their luck this week, I'm glad the apps themselves never had to deal with them.
