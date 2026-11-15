Hasheous uses the request connection address as the canonical client IP. Proxy headers are not read directly by the shared IP resolver.

## Request flow

1. ASP.NET Core's forwarded-header middleware runs early in the web request pipeline.
2. The middleware processes `X-Forwarded-For` and `X-Forwarded-Proto` only when the immediate connection peer is a trusted proxy.
3. `Common.GetContextRemoteIP(HttpContext)` reads `HttpContext.Connection.RemoteIpAddress`. This value is used by both Insights and `remote-ip` rate-limit partitions.

With no trusted proxy in front of the application, the connection peer address is used and client-supplied forwarding headers are ignored. If a reverse proxy is present but is not trusted, the proxy's address is used; clients may then share the same `remote-ip` rate-limit partition.

## Trusted proxy configuration

Configure the exact IP addresses of the proxies that connect directly to Hasheous. Use either `TrustedProxies` in `~/.hasheous-server/config.json`:

```json
{
  "TrustedProxies": [
    "10.0.0.2"
  ]
}
```

Or use the comma-separated `trustedproxies` environment variable:

```text
trustedproxies=10.0.0.2,10.0.0.3
```

The environment variable takes precedence over the JSON setting. Values must be individual IP addresses; CIDR ranges are not supported. An invalid configured address causes startup configuration to fail rather than silently trusting a different source. ASP.NET Core's built-in loopback proxy entries are retained.

The forwarded-header middleware keeps its default one-hop forwarding limit. For a proxy chain, configure the directly connected trusted proxy to provide the client address in the standard `X-Forwarded-For` header, or deliberately update the forwarding policy for the full trusted chain.

## Proxy header requirements

Hasheous no longer reads `true-client-ip`, `CF-Connecting-IPv6`, or `cf-connecting-ip` directly. A trusted proxy must provide the client address through `X-Forwarded-For` for that address to be used. Ensure the edge proxy sets or sanitizes this header; do not rely on values supplied directly by an untrusted client.

## Running behind Cloudflare

Cloudflare sends client-IP information in headers such as `CF-Connecting-IP` and `X-Forwarded-For`. Hasheous does not trust `CF-Connecting-IP` directly; it uses `X-Forwarded-For` only after ASP.NET Core confirms that the immediate peer is trusted.

`TrustedProxies` accepts exact IP addresses, not CIDR ranges. Cloudflare publishes proxy address ranges as CIDRs and those ranges can change, so they cannot be entered directly in the current Hasheous configuration. Do not put CIDR values in `TrustedProxies`; invalid entries prevent startup.

The recommended arrangement is:

```text
Client -> Cloudflare -> origin reverse proxy -> Hasheous
```

1. Restrict the origin reverse proxy to traffic from Cloudflare's published IP ranges. Keep Hasheous reachable only through that reverse proxy.
2. Configure the reverse proxy to accept Cloudflare's client-IP header only from Cloudflare source addresses, then set or overwrite `X-Forwarded-For` with that validated client address. Do not blindly pass through a client-supplied forwarding header.
3. Give the reverse proxy a stable IP on the network it shares with Hasheous, and add that exact address to `TrustedProxies` (or `trustedproxies`).
4. Verify that requests through Cloudflare are logged with the visitor's address, while direct requests to Hasheous and untrusted forwarding headers do not change the detected address.

Cloudflare's current published ranges are available at [Cloudflare IP addresses](https://www.cloudflare.com/ips/). Keep the reverse proxy's allowed source ranges up to date. If Cloudflare connects directly to Hasheous, the current exact-IP-only configuration cannot safely represent Cloudflare's published CIDR ranges; use an intermediate proxy or add CIDR support before trusting those ranges.

For rate-limit profile configuration, partition tokens, and window behavior, see [Rate Limiting](./Rate%20Limiting.md).