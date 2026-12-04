# Methodology

Each month a scanner on our own machine connects to one live site per platform the way a browser does, and records:

- **Hybrid post-quantum key exchange**: whether the server agrees to ML-KEM (X25519MLKEM768) on TLS 1.3. This is what protects traffic recorded today from being decrypted by a future quantum computer.
- **TLS 1.3** support.
- **Legacy TLS**: whether TLS 1.0 or 1.1 is still accepted.
- **Certificate**: key type and size (e.g. ECDSA P-256, RSA 2048-bit). Certificates are not yet post-quantum anywhere; this column is for later.

**Which host is checked.** Website builders and stores: a live customer site on the platform's shared domain (`checked: customer`). Web hosts, cloud hosts and CDNs, whose customers run on many servers: the company's own website (`checked: company`), a good sign but not proof for every customer site.

**Status.** Protected = ML-KEM on TLS 1.3 and no legacy TLS. Protected, one small leftover = ML-KEM but TLS 1.0/1.1 still accepted. Not yet = no ML-KEM. Could not check = the scan failed that month.

**Safety check.** A scan is only published when all platforms are present and no more than 10 failed.

**Limits.** One connection from one location per platform per month. Plans, regions and custom domains can differ. For a sure answer about one site, scan it at https://quanready.com.
