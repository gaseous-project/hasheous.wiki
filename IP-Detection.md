Hasheous uses the request connection address as the canonical client IP. Proxy headers are not read directly by the shared IP resolver.

## Request flow

1. ASP.NET Core's forwarded-header middleware runs early in the web request pipeline.
2. The middleware processes `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Forwarded-Host` only when the immediate connection peer is a trusted proxy.
3. `Common.GetContextRemoteIP(HttpContext)` reads `HttpContext.Connection.RemoteIpAddress`. This value is used by both Insights and `remote-ip` rate-limit partitions.

With no trusted proxy in front of the application, the connection peer address is used and client-supplied forwarding headers are ignored. If a reverse proxy is present but is not trusted, the proxy's address is used; clients may then share the same `remote-ip` rate-limit partition.

## Trusted proxy configuration

Configure the exact IP addresses of the proxies that connect **directly** to Hasheous. Use either `TrustedProxies` in `~/.hasheous-server/config.json`:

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

The forwarded-header middleware keeps its default one-hop forwarding limit. For a proxy chain, only the directly connected reverse proxy's address should be in `TrustedProxies`. That proxy is responsible for validating upstream headers (e.g., from CloudFlare) and forwarding the client IP via `X-Forwarded-For`.

## Proxy header requirements

Hasheous no longer reads `true-client-ip`, `CF-Connecting-IPv6`, or `cf-connecting-ip` directly. A trusted proxy must provide the client address through `X-Forwarded-For` for that address to be used. Ensure the edge proxy sets or sanitizes this header; do not rely on values supplied directly by an untrusted client.

## Running behind Cloudflare

Cloudflare sends client-IP information in headers such as `CF-Connecting-IP` and `X-Forwarded-For`. Hasheous does not trust `CF-Connecting-IP` directly; it uses `X-Forwarded-For` only after ASP.NET Core confirms that the immediate peer is trusted.

`TrustedProxies` accepts exact IP addresses, not CIDR ranges. Cloudflare publishes proxy address ranges as CIDRs and those ranges can change, so they cannot be entered directly in the current Hasheous configuration. Do not put CIDR values in `TrustedProxies`; invalid entries prevent startup.

### Recommended multi-hop setup: CloudFlare → Reverse Proxy → Hasheous

This is the recommended architecture for security and maintainability:

```text
Client → CloudFlare → origin reverse proxy → Hasheous
```

**Configuration steps:**

1. **Restrict reverse proxy ingress**: Configure your origin reverse proxy to accept traffic only from CloudFlare's published IP ranges. Keep Hasheous reachable only through that reverse proxy, never directly from the internet.

2. **Reverse proxy forwarding logic**:
   - Accept CloudFlare's client-IP header (e.g., `CF-Connecting-IP`) only from CloudFlare-sourced connections
   - Validate that requests originate from CloudFlare using its published IP ranges
   - Set or overwrite `X-Forwarded-For` with the validated client address
   - Do not blindly pass through a client-supplied forwarding header; always validate the source
   - Example: nginx config for reverse proxy
     ```nginx
     server {
       location / {
         # Trust CF-Connecting-IP only from CloudFlare
         if ($http_cf_connecting_ip != "") {
           set $client_ip $http_cf_connecting_ip;
         }
         
         proxy_pass http://hasheous_backend;
         proxy_set_header X-Forwarded-For $client_ip;
         proxy_set_header X-Forwarded-Proto $scheme;
         proxy_set_header X-Forwarded-Host $host;
       }
     }
     ```

3. **Configure Hasheous trusted proxy**: 
   - Assign a stable private IP to the reverse proxy on the network it shares with Hasheous (e.g., `10.0.0.2`)
   - Add that exact address to `TrustedProxies`:
     ```json
     {
       "TrustedProxies": ["10.0.0.2"]
     }
     ```

4. **Verification**: 
   - Log requests through CloudFlare and confirm they show the visitor's IP address in Hasheous logs
   - Confirm direct requests to Hasheous (bypassing the reverse proxy) do not pick up untrusted forwarding headers
   - Confirm spoofed `X-Forwarded-For` headers from untrusted sources are ignored

**Why this approach:**
- ASP.NET Core's one-hop forwarding limit prevents circular forwarding attacks
- Explicit IP trusting is more secure than CIDR-based allowlists that can become stale
- The reverse proxy validates upstream headers before forwarding, preventing header injection
- Hasheous sees the client IP correctly through a single trusted hop

**Maintaining CloudFlare ranges:** CloudFlare's current published ranges are available at [Cloudflare IP addresses](https://www.cloudflare.com/ips/). Keep the reverse proxy's allowed source ranges up to date. If CloudFlare connects directly to Hasheous, the current exact-IP-only configuration cannot safely represent CloudFlare's published CIDR ranges; use an intermediate proxy or add CIDR support before trusting those ranges.

## Single proxy behind Hasheous (simplified setup)

For a simpler setup with a single reverse proxy directly in front of Hasheous:

```text
Client → reverse proxy → Hasheous
```

1. Configure the reverse proxy to accept all traffic and forward it to Hasheous
2. Set the reverse proxy's IP address in `TrustedProxies` (e.g., `10.0.0.2`)
3. The reverse proxy should set `X-Forwarded-For` with the client IP, `X-Forwarded-Proto` with the protocol, and `X-Forwarded-Host` with the host
4. Hasheous will use the client IP from `X-Forwarded-For` for logging and rate limiting

## No proxy (direct access)

For development or testing without a proxy:

1. Leave `TrustedProxies` empty or omit it entirely
2. Hasheous will use the direct connection peer address as the client IP
3. Rate limiting and Insights logging will partition based on the direct connection address

## Debugging IP detection

To verify correct IP detection:

1. Check Insights logs to see which IP addresses are being recorded
2. Use rate-limit profile partitioning with `remote-ip` to confirm expected IP grouping
3. Monitor login logs in `Account` for the IP addresses being captured
4. If requests are showing proxy IPs instead of client IPs, verify that `TrustedProxies` is configured correctly with the direct proxy's address

For rate-limit profile configuration, partition tokens, and window behavior, see [Rate Limiting](./Rate%20Limiting.md).