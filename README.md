# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) VPNDetection Fastify Plugin

[![npm](https://img.shields.io/npm/v/vpndetection-fastify.svg)](https://www.npmjs.com/package/vpndetection-fastify)
[![license](https://img.shields.io/npm/l/vpndetection-fastify.svg)](LICENSE)

A Fastify plugin that decorates each request with what its address hides: a VPN, Tor, a proxy or a relay. Refuse by condition, or in the route. It asks the [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) API about an address the first time it sees one, and remembers the answer for an hour.

## Getting Started

```bash
npm install fastify vpndetection-fastify
```

Fastify 5 and 4 both work, on Node.js 22 or newer, and `request.vpndetection` is typed. Export your key as `VPNDETECTION_API_KEY`. [A free one](https://app.vpndetection.io/auth/signup?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) will do, and takes no card.

A reader poll is a good place to try it, since anyone with a VPN app can vote again from another country every ten seconds. This is `poll.mjs`:

```js
import Fastify from 'fastify';
import { vpndetection } from 'vpndetection-fastify';

export const app = Fastify({ logger: true, trustProxy: 'loopback' }); // nginx runs on this machine

await app.register(vpndetection, { apiKey: process.env.VPNDETECTION_API_KEY });

function weigh(result) {
    if (!result) return 'record';       // nobody could check: count it, marked so it can be taken out
    if (result.isRelay) return 'allow'; // Private Relay, or an office's gateway
    if (result.isTor) return 'refuse';
    if (result.isVpn) return 'ask';     // to sign in, so one person has one vote
    return 'allow';
}

app.post('/votes', async (request, reply) => {
    const outcome = weigh(request.vpndetection?.result);
    request.log.info({ outcome, failed: request.vpndetection?.error?.kind }, 'vote');
    if (outcome === 'refuse') return reply.code(403).send({ error: 'Votes over Tor are not counted' });
    if (outcome === 'ask') return reply.code(401).send({ next: 'sign-in' });
    return { counted: true, checked: outcome !== 'record' };
});
```

To serve it, import `app` in another file and call `app.listen({ port: 3000 })`. But you can vote as anybody before any port is open. Fastify's `inject` takes a `remoteAddress`, and the plugin looks that address up for real:

```js
import { app } from './poll.mjs';

for (const remoteAddress of ['89.187.164.246', '192.42.116.16', '130.237.28.40']) {
    const vote = await app.inject({ method: 'POST', url: '/votes', remoteAddress });
    console.log(remoteAddress, vote.statusCode, vote.body);
}
```

Between Fastify's own log lines you'll read:

```text
89.187.164.246 401 {"next":"sign-in"}
192.42.116.16 403 {"error":"Votes over Tor are not counted"}
130.237.28.40 200 {"counted":true,"checked":true}
```

The first is Proton VPN in Dallas, the second a Tor node in Amsterdam, and the third a university in Stockholm. Keep that file as a test, and add one with a wrong key. The vote should come back as `checked: false`, because then there is no `result`, only `request.vpndetection.error`. A route that reads `result.isVpn` without the `?.` answers `500` to everybody in that case, and a used-up quota is that case.

## Set `trustProxy` when you build the server

The plugin checks `request.ip`. Behind nginx or a load balancer that is the proxy's own address, until you tell Fastify which proxies to believe, and you can only do so as you build it:

```js
Fastify({ trustProxy: 'loopback' });                 // nginx on this machine
Fastify({ trustProxy: ['loopback', '10.0.0.0/8'] }); // and a load balancer in that subnet
```

nginx has a part in this as well. Give it `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`, or the header that reaches Fastify is whatever the visitor typed.

Two other values of `trustProxy` look right and aren't. With `true`, Fastify takes the first address in `X-Forwarded-For`, and a visitor on a VPN can send one header and be somebody else. With a number of hops, Fastify up to 5.12.0 trusts anyone who connects to the server directly. From 5.12.1 it trusts nobody, and every visitor is your proxy again.

You can tell when it's wrong by one warning in the log, `resolved the client address as 10.0.0.5, which is not a public address`. The plugin answers for a private address itself and finds nothing to report, so no VPN is ever noticed. It's normal on your own machine. A proxy with a public address gives you no warning, only one visitor who never leaves.

Some CDNs put the visitor in a header of their own. If the CDN is the only way to reach the server, name it: `ipSelector: headerIpSelector('CF-Connecting-IP')`, with `headerIpSelector` imported from this package. If it isn't, anyone who finds the server can write that header too. Any function from a request to an address will do as an `ipSelector`. [The visitor's address](https://docs.vpndetection.io/get-started/visitor-address?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) goes through the usual proxies one by one.

## Give the plugin a part of the app

Registered on the server itself, the plugin looks up everyone, including whoever tries `/wp-login.php`. Register it inside a scope and only that scope's routes wait for a lookup:

```js
await app.register(async (polls) => {
    await polls.register(vpndetection, { apiKey: process.env.VPNDETECTION_API_KEY });
    polls.post('/votes', castVote);
}, { prefix: '/polls' });

app.get('/results', showResults); // nobody is looked up here
```

The prefix goes on the scope. Given to the plugin, it does nothing, and a warning says so.

Scopes nest, and an inner one can be stricter. Hand both registrations one client, from the [`vpndetection` package](https://docs.vpndetection.io/sdks/nodejs?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify), so the second finds the first one's answer in the cache:

```js
const client = new VPNDetection({ apiKey: process.env.VPNDETECTION_API_KEY });

await app.register(async (members) => {
    await members.register(vpndetection, { client });
    members.post('/comments', addComment);

    await members.register(async (finals) => {
        await finals.register(vpndetection, { client, blockCondition: { isVpn: true } });
        finals.post('/finals/votes', castVote);
    });
});
```

Within a scope, `skip: (request) => request.method === 'GET'` lets requests by without a lookup. They have no `request.vpndetection`.

## Refuse by condition

`blockCondition` turns a visitor away in the `onRequest` hook, before Fastify reads the body, so nothing of a refused upload is ever parsed. It looks like the answer you'd refuse:

```js
blockCondition: { isTor: true }
blockCondition: [{ isTor: true }, { isVpn: true, location: { country: ['US', 'CA'] } }] // Tor, or a VPN in either country
blockCondition: { bot: { categories: ['ai_training'] } }                                // crawlers that read the web to train AI
```

A bot can have several `categories`, and one in common is enough. This third condition needs [a plan that answers `bot`](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify). On any other it matches nobody, and one warning tells you so, as it does for a detail missing inside an object, such as `vpn.confidence`. Nor can a condition make an exception: `isRelay: false` is ignored, so "servers, but not iPhone users" is a job for the route. More of both in [what a block condition can say](https://docs.vpndetection.io/get-started/web-apps?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify#what-a-block-condition-can-say).

The visitor gets a `403` with `{"error":"access denied"}`. To answer in the shape of your other errors, throw one:

```js
onBlocked: () => {
    throw Object.assign(new Error('Votes over Tor are not counted'), { statusCode: 403 });
},
```

**An `onBlocked` has to throw, or call `reply.send()`.** If it only returns an object, or writes a line to the log, it has sent nothing, so the visitor gets the default `403` instead and a warning says so once. When your answer comes later, from a timer say, return `reply`. There is no `request.body` yet at that point either.

## Send its messages to your logger

The plugin writes to `console.warn` and `console.error` until you point it at the server's own log:

```js
await app.register(vpndetection, {
    apiKey: process.env.VPNDETECTION_API_KEY,
    onWarn: (message) => app.log.warn(message),
    onError: (message) => app.log.error(message),
});
```

Set an alert on the second. It gets `quota_exceeded` while your quota is used up, and `unauthorized` or `forbidden` while your key is refused, each at most once a minute. It also gets `bad_request` when your `baseUrl` answers 404. A timeout (`network`), a server error or a rate limit goes to `onWarn`, as often. While any of these lasts, visitors go through with no condition applied, and `request.vpndetection.error.kind` has the reason, which is why the poll logs it with each vote. With `failClosed: true` they are all refused instead. [Which routes deserve that](https://docs.vpndetection.io/get-started/production?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) depends on what a wrong guess costs you.

## Don't refuse Google

A rule against bots or servers also refuses the crawlers you want. `allowBots: true` checks a crawler's `User-Agent` against its address, and one that its owner vouches for is never refused:

```js
await app.register(vpndetection, {
    apiKey: process.env.VPNDETECTION_API_KEY,
    allowBots: true,
    blockCondition: { userAgent: { verdict: 'spoofed' } },
});
```

This one refuses nobody except those pretending to be a crawler. The verdict takes a paid plan that answers it, and on any other a crawler is judged like everyone. In an hour, one address can have four crawler names checked, and a fifth isn't sent. `request.vpndetection.agentWithheld` is then `true`, so your own code can tell that apart from a plan without the verdict.

## Options

| Option | If you leave it out |
| --- | --- |
| `apiKey`, or `client` to share one | nothing to leave out: give one of the two |
| `blockCondition`, a condition or a list of them | nobody is refused |
| `onBlocked(request, reply, lookup)` | a `403` in JSON |
| `ipSelector(request)` | `request.ip` |
| `skip(request)` | every request is looked up |
| `allowBots` | `false`, a crawler is judged like anyone |
| `failClosed` | `false`, visitors go through when there's no answer |
| `timeoutMs`, `retries` | 2,500 and 0, since a visitor is waiting |
| `cache: { max, ttlMs }`, or `false` | 10,000 addresses, for an hour, in this registration |
| `baseUrl` | our API is asked. Name a server of yours to rehearse a failure |
| `onMissingField` | `'warn'`. With `'throw'`, a condition on a field you don't have is a `500`, which is useful in a test |
| `onWarn`, `onError` | `console.warn`, `console.error` |

An option it doesn't know is named in a warning as the plugin loads, so a misspelled `blockConditon` doesn't pass unnoticed. An empty condition would refuse everyone, and stops the server from starting.

If you see millions of different visitors a day, a [database on your own disk](https://docs.vpndetection.io/get-started/api-or-database?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) answers without the request.

## If a field isn't there

Your plan doesn't answer it, and nobody checked. That isn't the same as `false`, [though an `if` treats it so](https://docs.vpndetection.io/get-started/plans-and-fields?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify#a-missing-field-is-not-false):

```js
const { isHosting } = request.vpndetection?.result ?? {};
const network = isHosting === undefined ? 'not checked' : isHosting ? 'server' : 'not a server';
```

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify)

## License

This project is licensed under the [MIT License](LICENSE).
