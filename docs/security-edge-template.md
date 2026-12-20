# Secure Edge Configuration Template for .NET Web Applications

## Overview and Architecture

A typical request path is:

```text
User -> Cloudflare Proxy (TLS, WAF, DDoS protection)
	 -> Reverse proxy (for example, Nginx in Docker)
	 -> .NET application
```

All hostnames and origin addresses in this document are placeholders: `example.com`, `app.example.com`, `<ORIGIN_IPV4>`, and `<ORIGIN_IPV6>`. Replace them only in your private deployment configuration; do not publish real origin addresses.

## Origin Isolation: Blocking Direct Bypass

Allow inbound TCP traffic to origin ports 80 and 443 only from Cloudflare's published proxy IP ranges. Apply the restriction to both IPv4 and IPv6. Keep firewall policy symmetric across address families and ports; account for Docker-published ports with the host's appropriate forwarding policy (for example, the `DOCKER-USER` chain alongside `iptables` / `ip6tables`). Do not assume a host firewall frontend automatically filters Docker traffic.

Refresh the allowed Cloudflare ranges periodically from Cloudflare's authoritative IP range list. Automate updates with validation and a safe deployment/rollback process so a failed refresh does not accidentally expose the origin or lock out legitimate proxy traffic.

From a system outside Cloudflare's network, verify that direct connections to the origin are blocked:

```sh
curl -I --connect-timeout 5 --max-time 8 \
  --resolve "example.com:443:<ORIGIN_IPV4>" \
  https://example.com/

curl -I --connect-timeout 5 --max-time 8 \
  --resolve "example.com:443:[<ORIGIN_IPV6>]" \
  https://example.com/
```

A connection timeout or refusal is expected. Any successful TCP, TLS, or HTTP response means the origin is directly reachable and the isolation rules need investigation. Run equivalent checks for `app.example.com` if it routes to a separately exposed origin.

## Recommended HTTP Security Headers

Configure these headers at one deliberate layer (the edge, reverse proxy, or application) and verify that they are not duplicated or overwritten downstream. The examples below are Nginx-style directives; adapt them to the deployment and apply them to all relevant responses.

Use HSTS only when HTTPS is enforced for the host and every subdomain covered by `includeSubDomains`; request `preload` only after confirming the operational and preload-list requirements.

### Static or marketing site: `example.com`

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Cross-Origin-Resource-Policy "same-origin" always;
add_header Content-Security-Policy "default-src 'self'; base-uri 'self'; object-src 'none'; frame-ancestors 'self'; form-action 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; manifest-src 'self'; worker-src 'self'; upgrade-insecure-requests" always;
```

### Dynamic web application: `app.example.com`

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Cross-Origin-Opener-Policy "same-origin" always;
add_header Cross-Origin-Resource-Policy "same-origin" always;
add_header Cache-Control "no-store, no-cache" always;
add_header Pragma "no-cache" always;
add_header Content-Security-Policy "default-src 'self'; base-uri 'self'; object-src 'none'; frame-ancestors 'self'; form-action 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; manifest-src 'self'; worker-src 'self'; upgrade-insecure-requests" always;
```

The CSP intentionally omits `unsafe-inline` and `unsafe-eval`. Keep the policy restrictive; add only the exact origins and directives required by the application (for example, a specific analytics endpoint, CDN, or image host). Prefer nonce- or hash-based authorization when inline code is unavoidable. Keep `manifest-src 'self'` and `worker-src 'self'` unless a documented application requirement calls for otherwise. Test CSP in report-only mode before enforcement if the current site has not been inventoried.

Configure session and TempData cookies with `HttpOnly`, `Secure`, and `SameSite=Lax` unless a documented cross-site flow requires a different SameSite policy. Set cookie options in the application as well as reviewing proxy behavior; do not rely on the edge to repair insecure application cookies.

## Verification Checklist

- [ ] Inspect the complete redirect chain for both hostnames: `curl -I -L https://example.com/` and `curl -I -L https://app.example.com/`.
- [ ] Verify the required response headers on both domains; confirm the dynamic HTML responses include `Cache-Control: no-store, no-cache` and `Pragma: no-cache`.
- [ ] From outside Cloudflare, run the direct-origin IPv4 and IPv6 checks above. Confirm timeout/refusal, not a TLS or HTTP response.
- [ ] Review firewall rules for matching IPv4/IPv6 restrictions on ports 80/443, including Docker forwarding paths.
- [ ] Check proxy configuration directories for temporary or backup files (for example, `*.bak*`) before deployment.
