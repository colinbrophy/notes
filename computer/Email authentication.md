# Email authentication

When reading `Authentication-Results`, ask **which domain passed**. SPF and DKIM can both pass without authenticating the domain I see in `From:`.

- **SPF** checks whether the sending IP is authorised by the SMTP envelope sender’s domain (`smtp.mailfrom`).
- **DKIM** verifies a signature over selected headers and the signed body content using a public key in DNS. The signing domain is `d=` in the signature (`header.d` in the results).
- **DMARC** checks the visible `From:` domain (`header.from`). It passes if **either** SPF or DKIM passes for an aligned domain. Relaxed alignment normally means the same organisational domain; strict alignment requires an exact match. The domain’s published policy asks receivers how to handle failures (`none`, `quarantine` or `reject`).

For example, a newsletter from `news@example.org` might pass SPF and DKIM for `mailer.example.net`. Neither authenticates `example.org`, so DMARC fails unless another signature passes for an aligned domain. Conversely, forwarding can break SPF while an intact, aligned DKIM signature still lets DMARC pass.

A pass authenticates the domain, not the person or the safety of the message.

#ai-written
