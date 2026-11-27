# NFE.io — IPs públicos de saída / Public egress IP ranges

Lista oficial dos IPs de onde **saem** as chamadas da NFE.io para os seus sistemas (webhooks e integrações).
Libere a entrada a partir destes IPs no seu firewall.

| Formato | URL oficial | URL de reserva |
|---|---|---|
| JSON | https://ips.nfe.io/ips.json | https://raw.githubusercontent.com/nfe/public-ip-ranges/main/ips.json |
| Texto (1 CIDR por linha) | https://ips.nfe.io/ips.txt | https://raw.githubusercontent.com/nfe/public-ip-ranges/main/ips.txt |
| DNS (firewalls com regra por nome) | `egress.nfe.io` (registro A) | — |

## Como usar
- Prefira consumir `ips.json` e comparar o campo `syncToken` para detectar mudanças.
- Avisamos com **30 dias de antecedência** antes de incluir ou retirar um IP (`effective_from` de cada prefixo). O histórico de commits deste repositório é o registro público de mudanças.
- O IP é uma camada extra. **Valide sempre a assinatura HMAC dos webhooks** (veja a documentação de webhooks da NFE.io).
- Para chamar a API da NFE.io (`api.nfe.io`, `api.nfse.io`), libere a **saída por nome (FQDN)**; esses endereços usam CDN e os IPs de entrada mudam.

---

Official list of the IPs NFE.io uses for **outbound** calls to your systems (webhooks and integrations). Allow inbound traffic from these ranges. Changes are announced 30 days in advance (`effective_from`); the commit history is the public changelog. Always verify webhook HMAC signatures — IP allowlisting is defense in depth.

Este repositório é gerado automaticamente a partir da fonte interna. Não envie PRs. / Generated automatically; do not open PRs.
