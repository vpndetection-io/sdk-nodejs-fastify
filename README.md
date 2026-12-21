# [<img src="https://s3.vpndetection.io/vpndetection-public/brand/mark.svg" alt="VPNDetection" height="28"/>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) VPNDetection Fastify Plugin

[![npm](https://img.shields.io/npm/v/vpndetection-fastify.svg)](https://www.npmjs.com/package/vpndetection-fastify)
[![license](https://img.shields.io/npm/l/vpndetection-fastify.svg)](LICENSE)

The official [Fastify](https://fastify.dev) plugin for the [VPNDetection](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) API: it checks each visitor's IP for VPN, Tor and proxy use, and can block them with a 403.

It classifies the visitor behind each request: VPN, residential proxy, Tor, hosting, CDN, relay. It hands the answer to your handlers. Blocking is opt-in.

## Getting Started

```bash
npm install vpndetection-fastify
```

Requires Node.js 22 or newer and Fastify 4 or 5. TypeScript types are included.

**Start with a free API key**, no card needed: create one in the [console](https://app.vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify) and pass it in. A free key returns the core fields on its organization's quota: `ip`, `is_vpn`, Tor and relay detection, `is_anycast`, `hostname`, country-level `location` and `asn` with the AS's country and RPKI status. Past the quota, each lookup raises `quota_exceeded` until the quota resets, which this plugin treats as [a failed lookup](#when-a-lookup-fails). A paid plan answers more fields, each plan its own set ([pricing](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify)): the hosting, CDN and proxy flags and the provider behind each flag among them.

```js
import Fastify from 'fastify';
import { vpndetection } from 'vpndetection-fastify';

// trustProxy names the proxy whose X-Forwarded-For Fastify believes; see
// "Where the client address comes from" below.
const app = Fastify({ trustProxy: 'loopback' });

await app.register(vpndetection, { apiKey: process.env.VPNDETECTION_API_KEY });

app.get('/', async (request) => {
    const { result } = request.vpndetection;
    return result.isVpn ? 'Hello, VPN user' : 'Hello';
});

await app.listen({ port: 3000 });
```

By default nothing is blocked. Every request gets a `request.vpndetection` and your own code decides what to do with it, since whether a VPN visitor is a problem depends on what they're doing.

## Blocking

Pass a `blockCondition` and a matching request is answered with `403` and never reaches your handlers.

```js
await app.register(vpndetection, {
    apiKey: process.env.VPNDETECTION_API_KEY,
    blockCondition: { isVpn: true },
});
```

A condition is written in the shape of a result, and only the members you name are considered. That lets it reach the evidence, not just the flags:

```js
blockCondition: { isVpn: true, vpn: { provider: 'nordvpn' } }         // one provider
blockCondition: { isResproxy: true, resproxy: { hits: { gte: 5 } } }  // a numeric threshold
blockCondition: { vpn: { confidence: ['high', 'medium'] } }           // any of these
blockCondition: [{ isTor: true }, { isResproxy: true }]               // a list is OR
blockCondition: { isBot: true }                                       // a bot, such as a crawler, on a plan that answers it
```

Values are matched by equality, strings without regard to case. An array means any-of. `{ gte, gt, lte, lt }` compares numbers, and every bound you give must hold, so two of them are a range. A member the answer holds as a list (`web`, `pubproxy.protocols`, `bittorrent.clients`, `bot.agents`, `bot.categories`) matches when any element does: `{ pubproxy: { protocols: 'socks5' } }` matches a proxy that speaks SOCKS5 among others, and an object term such as `{ web: { port: 443 } }` must match one element in full. Members you set to `false` or `null` are ignored, so a condition states the signals you act on; one that constrains nothing would match every request, and is refused when the middleware is created rather than silently blocking all your traffic.

Replace the refusal with `onBlocked`:

```js
await app.register(vpndetection, {
    apiKey: process.env.VPNDETECTION_API_KEY,
    blockCondition: { isVpn: true },
    onBlocked: (request, reply) => reply.status(403).send({ error: 'VPN not allowed' }),
});
```

`onBlocked` may be async; it is awaited, so the route handler never runs.

## Let a verified crawler through

`allowBots` sends a request's own `User-Agent` with its lookup when it names a crawler, and a request whose answer's `userAgent.verdict` is `verified`, a crawler its operator vouches for such as Googlebot from Google's addresses, is never blocked, whatever `blockCondition` matches. The answer is still on `request.vpndetection`:

```js
await app.register(vpndetection, {
    apiKey: process.env.VPNDETECTION_API_KEY,
    blockCondition: { isBot: true },
    allowBots: true,
});
```

A client claiming to be a crawler from an address its operator does not vouch for reads `spoofed`, so `blockCondition: { userAgent: { verdict: 'spoofed' } }` refuses a forged crawler. Any other agent, or none, is not sent, since its verdict could only be `not_bot`. One address is looked up with at most four crawler agents an hour: past those its lookup sends none, and a request passes as a crawler only where the answer's `bot.verified` is true. It is off by default, and then no agent is sent and the cache keeps one answer per address rather than one per address and agent. Not every plan answers the verdict ([pricing](https://vpndetection.io/pricing?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify)): on a key whose plan does not, no crawler is let through, and a served answer without one is reported once under `onMissingField`.

## Where the client address comes from

Get this setting right, or none of the above works.

By default the plugin uses `request.ip`, which is Fastify's own accessor. **Fastify resolves `request.ip` to the socket peer unless you built the server with `trustProxy`.** So if your app sits behind nginx, a load balancer, or a CDN and you have not set it, every visitor arrives wearing your proxy's address, and that is the address that gets checked: VPN visitors pass unnoticed, and if it is a hosting address, a hosting rule blocks everyone. nginx on the same machine is `127.0.0.1` and a load balancer usually has a private address, which the plugin answers locally without a lookup, flagging nobody and logging a warning.

If you are behind a proxy you control, setting Fastify's own option to that proxy's address is the right fix and everything else here follows from it:

```js
const app = Fastify({ trustProxy: 'loopback' });    // a proxy on the same machine, over 127.0.0.1 or ::1
const app = Fastify({ trustProxy: '10.0.0.0/8' });  // or your load balancer's subnet
```

Name your proxies rather than setting `true`. With `true`, `request.ip` is the left-most `X-Forwarded-For` entry, and the visitor writes that one: nginx, AWS's Application Load Balancer and Cloudflare all append to the header rather than replace it, so a visitor on a VPN who sends `X-Forwarded-For: 1.1.1.1` is looked up as `1.1.1.1`. Keep `true` only behind an edge you control that overwrites `X-Forwarded-For`.

For an edge that writes the address into its own header, name the header:

```js
import { headerIpSelector } from 'vpndetection-fastify';

await app.register(vpndetection, {
    apiKey: process.env.VPNDETECTION_API_KEY,
    ipSelector: headerIpSelector('CF-Connecting-IP'),  // or True-Client-IP, or your own
});
```

That header is read from every connection, whatever your proxy settings, so name it only when your edge is the one way in: let only its published address ranges reach the app, or have your own proxy drop the header from every other connection. Otherwise a visitor who reaches the app directly picks the address that gets looked up.

`xffIpSelector()` reads `X-Forwarded-For` directly. The left-most entry is whatever the caller sent, since proxies append to that header, so trust it only when an edge you control overwrites it. If you know how many proxies sit in front, count from the right instead: `xffIpSelector({ depth: 1 })` is the address your nearest proxy saw.

Anything else, pass your own function. It receives the Fastify request and returns an address:

```js
ipSelector: (request) => request.headers['x-real-ip'] ?? request.ip,
```

If the address resolves to a private one, the middleware says so once on `console.warn`. That is expected on localhost and is the signal to fix your configuration anywhere else.

## When a lookup fails

The request is let through, and the reason is recorded on `request.vpndetection.error`. Our outage should not become yours, so a network failure, an exhausted quota or a rejected key all fail open.

```js
app.get('/', async (request) => {
    const { result, error } = request.vpndetection;
    if (error) {
        request.log.warn({ kind: error.kind }, 'vpndetection unavailable');
    }
    return result?.isVpn ? 'Hello, VPN user' : 'Hello';
});
```

Pass `failClosed: true` to block instead. Private addresses are answered locally and never fail, so this will not lock you out in development.

A key past its organization's quota is a failed lookup too. The client raises `quota_exceeded`, so the request is let through with no `result` and no condition evaluated, `request.vpndetection.error.kind` is `quota_exceeded`, and `failClosed` refuses it. A spent quota is logged at error level, naming `quota_exceeded`, at most once a minute (`onError` takes the message, `console.error` by default). An answer whose `capReached` is true (none is today) fails the same way, with the answer as `error.result`, and shares that log.

## Cost and latency

Answers are cached per plugin registration for an hour, so a returning visitor costs nothing, and private addresses never leave the process. A cache miss is one request to our API, bounded at 2500 ms by default and not retried: on a request path, failing open fast beats holding a visitor while we retry. Both are adjustable, along with the cache itself:

```js
await app.register(vpndetection, {
    apiKey: KEY, timeoutMs: 1000, retries: 1, cache: { max: 50000, ttlMs: 600000 },
});
```

Register it inside a scope to confine it to those routes, or skip what you do not care about:

```js
await app.register(async (scope) => {
    await scope.register(vpndetection, { apiKey: KEY });
    scope.get('/checkout', handler);
});

await app.register(vpndetection, {
    apiKey: KEY, skip: (request) => request.url.startsWith('/static'),
});
```

If you already hold a `VPNDetection` client, pass it as `client` and the plugin will share it rather than building a second cache.

An option the plugin does not read, such as `blockConditon` or `block_condition`, does nothing, so it is reported through `onWarn` (`console.warn` by default) when the plugin is registered, naming the option it may have meant.

A registration nested in a scope that already has one runs after it, and its answer replaces the outer one on the routes it covers. Give both the same client and the second lookup is a cache hit, so this flags every account route and blocks only at checkout, for one request per visitor:

```js
const client = new VPNDetection({ apiKey: KEY });  // from 'vpndetection'

await app.register(async (account) => {
    await account.register(vpndetection, { client });
    account.post('/signup', signupHandler);

    await account.register(async (checkout) => {
        await checkout.register(vpndetection, { client, blockCondition: { isVpn: true } });
        checkout.post('/checkout', checkoutHandler);
    });
});
```

Beyond a few million distinct visitors a day, stop calling the API per request: [download the dataset](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify#databases) and look addresses up locally instead.

## Absent is not false

A free key's answers leave out `isHosting`, `isCdn`, the five proxy flags (`isIspproxy` among them), the carrier, satellite and service flags, `isBot`, `bot`, `userAgent`, `company` and `abuse`, the paid members of `location` such as `location.city`, and the AS's `type`, and of the detail behind each flag, `ispproxy` included, they carry only Tor's and relay's. A field your plan does not include is `undefined`, which means "not in your plan" rather than "checked, and no".

`isVpn` and the AS's `type` read `undefined` when an answer leaves them out, never `false` or `''`: the AS's `type` on a free key's answers, and `isVpn` on any answer that ever lacked it. `result.raw` has them only when the API sent them, and a `blockCondition` on `isVpn` against an answer without it is reported under `onMissingField` and never matches.

```js
request.vpndetection.result.isHosting ?? false   // when you only want the flag
```

A `blockCondition` naming a member your plan does not serve can never match, so the plugin warns once instead of failing silently. Set `onMissingField: 'throw'` to make it an error. A condition on `isBot` or `asn.type` with a free key is one: both are a paid plan's, so it never matches and is reported as missing, `asn.type` by its path.

## Other Libraries

There are official VPNDetection client libraries available for many languages including PHP, Python, Go, Java, Ruby, and many popular frameworks such as Django, Rails, and Laravel. See our GitHub at https://github.com/vpndetection-io for more.

## About VPNDetection

VPN Detection API: Accurate anonymity detection identifying VPNs, residential proxies, hosting servers, Tor nodes, CDNs, relays and more.

[<picture><source media="(prefers-color-scheme: dark)" srcset="https://s3.vpndetection.io/vpndetection-public/brand/logo-dark.svg"><img src="https://s3.vpndetection.io/vpndetection-public/brand/logo.svg" alt="VPNDetection" height="40"/></picture>](https://vpndetection.io/?utm_source=readme&utm_medium=referral&utm_campaign=sdk-nodejs-fastify)

## License

This project is licensed under the [MIT License](LICENSE).
