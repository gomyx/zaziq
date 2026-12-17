# zaziq design notes

These design notes explain why zaziq keeps its cname map report sorted, small and free of runtime dependencies.

Covers cname map for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- SPF allows at most 10 DNS lookups during evaluation, so this case is handled explicitly.
