# S007 Edge Cases

| ID | Scenario | Expected Behavior |
|----|----------|-------------------|
| S007-EC-001 | DNS listen address cannot be bound at startup | Daemon startup fails with `DNS filter failed to bind <address>`; the DNS server is started once at startup and is not restarted by `outcall bridge up` or `down`. `outcall dns status` reports `inactive` whenever the server is not running. |
| S007-EC-002 | All upstream resolvers unreachable | `outcalld` returns SERVFAIL (RCODE 2) to the container. A warn-level log entry records the failure. The query is not retried automatically. |
| S007-EC-003 | Upstream resolver times out | `outcalld` waits `DNS_UPSTREAM_TIMEOUT_MS` then tries the next upstream. If all upstreams time out, returns SERVFAIL. |
| S007-EC-004 | Malformed DNS query | A packet shorter than the 12-byte header is dropped silently. When the header can be read but the rest cannot be decoded, the DNS server library answers FORMERR before the filter's handler, and its peer check, runs. No rule is evaluated and nothing is forwarded upstream. |
| S007-EC-005 | Rule engine unavailable (e.g., rules directory missing) | The rule engine has no unavailable state: a missing rules directory loads an empty rule set, and a rule whose CEL evaluation errors counts as no match. Every query then falls to the default block and receives NXDOMAIN. `outcalld` **MUST NOT** silently allow queries when the rule engine cannot evaluate. |
| S007-EC-006 | Query for outcalld's own address (bridge gateway IP) | Evaluated by the rule engine like any other query. No special-casing. |
| S007-EC-007 | Cache full (max entries reached) | Evict the least-recently-used entry to make room for the new one. No queries are dropped due to a full cache. |
| S007-EC-008 | Port 53 already in use | `outcalld` logs an error and aborts daemon startup. It **MUST NOT** continue with managed containers while DNS enforcement is unavailable. |
| S007-EC-009 | Hostname exceeds 253 characters (DNS max) | `outcalld` returns FORMERR (RCODE 1). The query is not forwarded to the rule engine. |
| S007-EC-010 | Rapid duplicate queries for the same hostname | The first query is forwarded; concurrent duplicate queries for the same `(hostname, record_type)` **SHOULD** coalesce and share the upstream response. |
| S007-EC-011 | EDNS0 OPT record in query | `outcalld` **MUST** handle EDNS0 queries. The OPT record is preserved when forwarding to upstream. The advertised UDP buffer size from the client is respected when determining whether to truncate. |
| S007-EC-012 | Daemon shutdown while queries are in-flight | In-flight queries get up to 5 seconds to complete. After the grace period, remaining queries are dropped and sockets are closed. |
| S007-EC-013 | Upstream returns SERVFAIL | `outcalld` tries the next upstream if available. If all upstreams return SERVFAIL, the SERVFAIL is returned to the container. The response is not cached. |
| S007-EC-014 | PTR (reverse DNS) queries | Evaluated by the rule engine with `dns.query` set to the reverse lookup name (e.g., `1.0.200.10.in-addr.arpa`) and `dns.record_type` set to `"PTR"`. If allowed, forwarded to upstream. |
| S007-EC-015 | DNS amplification or unmanaged source | The DNS server binds only to the bridge gateway IP and resolves every source through the managed-container identity index. Unknown sources receive REFUSED and are counted as blocked. |
| S007-EC-016 | Cached answer contains a newly disallowed private address | Reapply the current matched rule's address policy; do not trust the policy that was active when the raw answer was cached. |
| S007-EC-017 | Direct-IP answer uses a different address family than the managed source | Return the allowed DNS answer, but do not create a mixed-family nftables grant. The bridge's family policy remains authoritative. |
