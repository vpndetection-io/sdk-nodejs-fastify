# Changelog

What each release changed for you, newest first. Each line is a commit's summary, linked to its full description and diff. Releases before 2.0.3 are described by their release commits.

## 3.0.11 - 2026-12-29

### Fixes

- Require vpndetection 6.5.1: an address written with its port is checked, an async skip is obeyed, a base URL with an @ past its host is refused, and allowBots knows three more crawlers ([`2bc7bc0`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/2bc7bc0bbb7ac7ad30fcbc754c444c66653b9f90))

## 3.0.10 - 2026-12-28

### Features

- Require vpndetection 6.5.0: a proxy says how it matched, a rejecting onWarn or onError no longer ends the process, and allowBots knows five more crawlers ([`6ea4096`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/6ea40964d2e6c8ff46e7f239908e1ab20efbe834))

### Fixes

- An onWarn whose promise rejects no longer ends the process ([`ebfd958`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/ebfd95872987008da26e02a073d4315ae784cd5a))

## 3.0.9 - 2026-12-27

### Fixes

- Require vpndetection 6.4.2: recognize 4 more crawlers, expire cached answers on Workers, log a wrong base URL, and refuse a base URL with a login ([`7780a13`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/7780a13843fefb88bdbb85f6f25261fa7df9c88e))

## 3.0.8 - 2026-12-26

### Fixes

- Require vpndetection 6.4.1: recognize 8 more crawlers, and refuse an unreadable userAgents key or null database metadata ([`104e658`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/104e658cc12fd639da9cc32eb52c97a042dbf9fd))

## 3.0.7 - 2026-12-25

### Features

- Require vpndetection 6.4.0: an empty condition entry is refused, text that is no address is never looked up, and a withheld crawler agent is said ([`a4a866a`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/a4a866a79cc424595a19164e455b0d4b2b1c4614))

## 3.0.6 - 2026-12-24

### Features

- Require vpndetection 6.3.0: failed lookups are logged, long User-Agents are cut, and Node resolution finds the types ([`7672594`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/7672594b2b9e1e96aad01398959842956e5141ee))

### Fixes

- Refuse with a 403 when onBlocked sends no reply ([`423fa49`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/423fa49cecea6be6673c07d473dbf647f89f3caa))
- Answer a 500 with internal error alone when a block condition names a field your plan lacks ([`4e18b4c`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/4e18b4c544320d7ab229fedb680c4fb92802576d))

## 3.0.5 - 2026-12-23

### Fixes

- Require vpndetection 6.2.3: its requests work under Deno ([`80dccdc`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/80dccdc80cb3ffa724bcd608081e22e0ba399098))

## 3.0.4 - 2026-12-22

### Fixes

- Require vpndetection 6.2.2: non-public client addresses warn once ([`4b59045`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/4b590456c674a1266e57f4e47715a9784baf1024))

## 3.0.3 - 2026-12-19

### Fixes

- Require vpndetection 6.2.1: a bound with no number is refused at build ([`2b04a72`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/2b04a7255fa56813e9643864ec69a2294d201de7))

## 3.0.2 - 2026-12-10

### Features

- Warn at build of an option it does not read, on vpndetection 6.2.0 ([`c96ac79`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/c96ac79ce7aa6d6f7967a583bb25c4c9a7c543df))

## 3.0.1 - 2026-12-05

### Features

- Require vpndetection 6.1.0: ISP proxies, and a spent quota logged once a minute ([`ecb700e`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/ecb700e5c354c79da14885017c05865987a9a153))
- ISP Proxy IP: name is_ispproxy and ispproxy in the README ([`bd87fc6`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/bd87fc69196e64f8475e370d0ff8e937e488a170))
- Log a spent quota (429 quota_exceeded) once a minute ([`9e48a34`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/9e48a34fd17072f753381ec53a7d23be9ce6ac4c))

## 3.0.0 - 2026-11-29

### Breaking changes

- Require vpndetection 6.0.0: a capped answer raises quota_exceeded, and the middleware fails open and logs it ([`89d1476`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/89d1476e8db9a33ef5b2f3a96ae845234a62a825))

### Fixes

- README and tests: a capped lookup fails open with no answer, and absent is not false ([`dcd8cdd`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/dcd8cdd063b41e2203992e8a24158ffba04ed7a6))

## 2.1.7 - 2026-11-29

### Features

- Require vpndetection 5.24.0: a free key's answer without is_vpn is read ([`5168626`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/51686264fa42af7bcba19a35e478e9a62359e5a3))

### Fixes

- README: the free plan, and what a free key's answers hold ([`b1bc4b6`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/b1bc4b653b4594583580b4529cd9401d9f15586a))

## 2.1.6 - 2026-11-28

### Fixes

- Require vpndetection 5.23.1: a bogon's answer reports no missing member ([`1432022`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/14320227302e21e55b62bbe62fdde05a2a56e202))

## 2.1.5 - 2026-11-27

### Features

- Require vpndetection 5.23.0: a keyless answer without the AS's type reads ([`c6c1803`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/c6c1803a195bfe6a84f8dbe113aba4fd3f16c6eb))

## 2.1.4 - 2026-11-26

### Fixes

- Require vpndetection 5.22.1: a condition on the verdict is no plan gap for a request that sent no agent ([`faaa15e`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/faaa15e07d8100644a7fa6b93d9bb12b4053dbac))

## 2.1.3 - 2026-11-26

### Features

- Require vpndetection 5.22.0: allowBots sends only a crawler's User-Agent, at most four an address ([`af1f4d1`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/af1f4d19b5d4254bb4fb33bd6f306fb1f8436041))

## 2.1.2 - 2026-11-25

### Fixes

- Require vpndetection 5.21.1: its README and doc comments name the Data plan, not the retired plans ([`84cf404`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/84cf4046c5a07b424e5a5c3167f60723f409f0f1))

## 2.1.1 - 2026-11-24

### Fixes

- Require vpndetection 5.21.0: a condition on a list member, such as pubproxy.protocols or a web row's port, matches any element ([`d3f0e6e`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/d3f0e6e39ca23dfb49c9caa7d3ec4e5cf00b35c0))

## 2.1.0 - 2026-11-24

### Features

- Let a verified crawler through with allowBots ([`d7f16c7`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/d7f16c7662520481c7f282dab5a7a3a4b60a9546))
- Require vpndetection 5.20.0: a user agent sent with a lookup, and twelve first_seen and last_seen members read as dates ([`541b90c`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/541b90c0a638c0cc1439c938ca7ff507021ffed2))

## 2.0.41 - 2026-11-23

### Fixes

- Require vpndetection 5.19.2: a per-call timeout on a dataset download is refused rather than ignored ([`cf79d3a`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/cf79d3ad59e25fd6c8fbcf957a001c6faae2fac3))

## 2.0.40 - 2026-11-23

### Fixes

- Require vpndetection 5.19.1: a timeout or retry count no lookup can run is refused when the middleware is built ([`18ce9cc`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/18ce9ccdfa91ec19dd5e3162821623cd335ce153))

## 2.0.39 - 2026-11-23

### Features

- Require vpndetection 5.19.0: every request names the SDK in its User-Agent ([`c357f81`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/c357f81b2a4a4fc1b2f301842ff7ad37ba4eb70d))

## 2.0.38 - 2026-11-22

### Features

- Require vpndetection 5.18.0: isBot and bot, and an AS without its country or RPKI status is refused ([`b4914da`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/b4914da16694ce06a07024f3f61a6b28e26c0817))

## 2.0.37 - 2026-11-22

### Fixes

- Require vpndetection 5.17.1: a cache TTL or size that is not a whole number from 1 is refused ([`432f15b`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/432f15b7f1fed6065184c19c688ea07665318bb6))

## 2.0.36 - 2026-11-20

### Features

- Require vpndetection 5.17.0: a lookup reads the network, service, company and abuse members ([`ab1f9e5`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/ab1f9e544643859e6e7a85823dee035004842a2d))

## 2.0.35 - 2026-11-19

### Fixes

- Require vpndetection 5.16.2: a reduced answer is cached a minute at most ([`ded05a3`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/ded05a3a4a67112db2b12e35842645a3358e9924))

## 2.0.34 - 2026-11-19

### Fixes

- Require vpndetection 5.16.1: re-pinned to spec 2026.11.18 ([`03c53ff`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/03c53ffa4ef116d94505a4d890a563120b4ee1f0))

## 2.0.33 - 2026-11-18

### Fixes

- Require vpndetection 5.16.0: cap_reached past a paid plan's overage cap ([`e4662ec`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/e4662ec5966ec350a5bed187c98cf347d92f6672))

## 2.0.32 - 2026-11-16

### Fixes

- Require vpndetection 5.15.0: the plan's name ([`3086cf1`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/3086cf12b42090a8d884198bab7a8a0506eb3bb1))

## 2.0.31 - 2026-11-14

### Fixes

- Require vpndetection 5.14.0: is_bogon on every answer, and provider_name beside each provider ([`a146980`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/a146980600fe71d609b5d0d61befae9c858d3c2c))

## 2.0.30 - 2026-11-11

### Fixes

- Require vpndetection 5.13.2: Unlimited, the free plan, never the Unlimited tier ([`4104497`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/41044979fdc3df397d071f76b42b959c8755524e))

## 2.0.29 - 2026-11-11

### Fixes

- Require vpndetection 5.13.1: the free plan's daily trial, never a trial key ([`01d9319`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/01d9319d570b2c948c89385c46895b3c2ce8d425))

## 2.0.28 - 2026-11-11

### Features

- Require vpndetection 5.13.0: trial_expired on a trial key's answers ([`433f95d`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/433f95d4df6dc0a3a3e52649d89b49828d3b66cf))

## 2.0.27 - 2026-11-11

### Fixes

- Require vpndetection 5.12.2: the Unlimited tier and its terms ([`b28b8f1`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/b28b8f1fdaef23c44138c09c9bebbdc300d8f719))

## 2.0.26 - 2026-11-11

### Fixes

- Require vpndetection 5.12.1: plainer words on lookups without a key ([`586221d`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/586221dfb478eba3302e965511641fb6d3c3bd09))

## 2.0.25 - 2026-11-11

### Features

- Require vpndetection 5.12.0: a lookup without a key answers more ([`d0f2dcc`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/d0f2dcc667a1f5922de08693f33837906d9dae03))

## 2.0.24 - 2026-11-07

### Features

- Require vpndetection 5.11.0: downloads take the build a webhook names ([`db82f86`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/db82f86a613c68ad226c57addafdac5df610978c))

## 2.0.23 - 2026-11-07

### Fixes

- Require vpndetection 5.10.4, which refuses a bad client concurrency as bad_request ([`c7eeb73`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/c7eeb73f5262c862276fd25731059689b2de7ad7))

## 2.0.22 - 2026-11-04

### Fixes

- Require vpndetection 5.10.3, which sends no poll at the deadline ([`7cecacb`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/7cecacb1898b5119e23ac8a6733bb3da586db0a9))

## 2.0.21 - 2026-10-26

### Fixes

- Require vpndetection 5.10.2, which reads dates as RFC 3339 alone ([`f9c19fe`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/f9c19fe02b64bd29b7607b867220eaf70bb6730e))

## 2.0.20 - 2026-10-23

### Fixes

- Require vpndetection 5.10.1, which types every answer member ([`f02e0f5`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/f02e0f50ae6c0873546994d50f1feac44b23a19b))

## 2.0.19 - 2026-10-20

### Features

- Require vpndetection 5.10.0: lookup results carry location and asn ([`246e720`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/246e72076808e2333704c5b9362ae65846d0d472))

## 2.0.18 - 2026-10-20

### Fixes

- Require vpndetection 5.9.0: oauth.register, and OAuth answers that are not JSON ([`774f07a`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/774f07a02aa6c763e64eb3ec7f783f4da424cb78))

## 2.0.17 - 2026-10-20

### Fixes

- Require vpndetection 5.8.1: a batch entry is read by the answer's own keys ([`8603aae`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/8603aae7e860d64d6e77c383797d23e92f5b035d))

## 2.0.16 - 2026-10-19

### Fixes

- Require vpndetection 5.8.0: num_ports and num_proxies in the pubproxy detail ([`a1f55ea`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/a1f55eabb1d04b4d2a3576a6af9747fd3f1c047d))

## 2.0.15 - 2026-10-18

### Fixes

- Require vpndetection 5.7.0: isPubproxy and the pubproxy detail ([`f1ba720`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/f1ba720300b6becaa274a4a34572115e4e8117dd))

## 2.0.14 - 2026-10-17

### Features

- Require vpndetection 5.6.0: OauthMetadata carries registration_endpoint ([`849f1fe`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/849f1fe91bf4780a028669ba9fb1b4c5783c6e0b))

## 2.0.13 - 2026-10-16

### Fixes

- Require vpndetection 5.5.3: the spec re-pinned to 2026.10.15 ([`e4bb203`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/e4bb203546e976d4da514bc5851c168ecbb593b3))

## 2.0.12 - 2026-10-12

### Fixes

- Require vpndetection 5.5.2: an unreadable answer is retried, a blank key sends none ([`99b782c`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/99b782cc93456aadeccd07044e09ca0822a405d3))

## 2.0.11 - 2026-10-10

### Fixes

- Require vpndetection 5.5.1: no Retry-After is waited out after the last attempt ([`d0a37cf`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/d0a37cfa943fc7349290e8823fa0ac8b5fd1116f))

## 2.0.10 - 2026-10-08

### Fixes

- Allow a nested registration in a scope that already has one ([`bb276f1`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/bb276f1d4786c6870239fa6dd519a9a9287e4b76))

## 2.0.9 - 2026-10-05

### Features

- Require vpndetection 5.4.0: the authorization code sign-in ([`a0bd15c`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/a0bd15c84a003e8178c022440ae8f8eaa268250a))

## 2.0.8 - 2026-10-04

### Fixes

- Require vpndetection 5.3.4, re-pinned to spec 2026.10.03 ([`3c34ed3`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/3c34ed30e2dae43138da3b143bc2b9729bb5be25))

## 2.0.7 - 2026-09-29

### Fixes

- Require vpndetection 5.3.3: 26 more reserved ranges are answered locally ([`067b741`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/067b7417dfec0de41c787e0711a30d986b21f0bc))

## 2.0.6 - 2026-09-28

### Fixes

- Require vpndetection 5.3.2: IPv4-mapped visitors are looked up, not waved through ([`c0afec6`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/c0afec608cd8b136e25683b18472b6ad27975a5b))

## 2.0.5 - 2026-09-27

### Fixes

- Require vpndetection 5.3.1: no doubled slash, impossible timeouts refused, poll cut ([`a33e3be`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/a33e3be2ef0cd05af1018f1d0daf5ea15855cb01))

## 2.0.4 - 2026-09-27

### Features

- Require vpndetection 5.3.0: OauthMetadata carries client_id_metadata_document_supported ([`07625b0`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/07625b02387877504f181f351e0c1e3dbc8076a0))

## 2.0.3 - 2026-09-25

### Fixes

- Raise the base floor to vpndetection 5.2.2 ([`1a97ee8`](https://github.com/vpndetection-io/sdk-nodejs-fastify/commit/1a97ee8e89e5d9cfd3daac8ac6f36ba06505f2f3))
