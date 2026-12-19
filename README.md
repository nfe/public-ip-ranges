# NFE.io — IPs públicos de saída / Public egress IP ranges

Lista oficial dos IPs de onde **saem** as chamadas da NFE.io para os seus sistemas (webhooks e integrações).
Libere a entrada a partir destes IPs no seu firewall.

| Arquivo | URL oficial | Também em | Reserva |
|---|---|---|---|
| IPs (JSON, estilo AWS/GitHub) | https://ip-ranges.nfe.io/ip-ranges.json | https://api.nfe.io/ip-ranges | https://raw.githubusercontent.com/nfe/public-ip-ranges/main/ip-ranges.json |
| IPs (texto, 1 CIDR por linha) | https://ip-ranges.nfe.io/ip-ranges.txt | — | https://raw.githubusercontent.com/nfe/public-ip-ranges/main/ip-ranges.txt |
| Metadados (IPs, domínios, segurança de webhooks, OIDC; estilo `api.github.com/meta`) | https://ip-ranges.nfe.io/meta.json | https://api.nfe.io/meta | https://raw.githubusercontent.com/nfe/public-ip-ranges/main/meta.json |
| Intermediárias ICP-Brasil do certificado de cliente mTLS (PEM). A folha vai no handshake; fingerprint no `meta.json` | https://ip-ranges.nfe.io/ca/intermediates.pem | — | https://raw.githubusercontent.com/nfe/public-ip-ranges/main/ca/intermediates.pem |
| DNS para firewalls com regra por nome | `egress.nfe.io` (registro A) | — | — |

## Como usar
- Prefira consumir `ip-ranges.json` (chave `hooks`) e comparar o campo `syncToken` para detectar mudanças.
- Avisamos com **30 dias de antecedência** antes de incluir ou retirar um IP (`effective_from` de cada prefixo). O histórico de commits deste repositório é o registro público de mudanças.
- O IP é uma camada extra. **Valide sempre a assinatura HMAC dos webhooks** (veja a documentação de webhooks da NFE.io).
- Para chamar a API da NFE.io (`api.nfe.io`, `api.nfse.io`), libere a **saída por nome (FQDN)**; esses endereços usam CDN e os IPs de entrada mudam.

---

Official list of the IPs NFE.io uses for **outbound** calls to your systems (webhooks and integrations). Allow inbound traffic from these ranges. Changes are announced 30 days in advance (`effective_from`); the commit history is the public changelog. Always verify webhook HMAC signatures — IP allowlisting is defense in depth.

Este repositório é gerado automaticamente a partir da fonte interna. Não envie PRs. / Generated automatically; do not open PRs.
