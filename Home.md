# 🧪 Testes de Performance

Documentação dos testes de performance aplicados via simulações com VUs, iteração, variação de headers e bodies, manipulação de carga, e condições anômalas.

---

## 1. ✅ Testes de Fluxo Nominal (Happy Path)
- [Fluxo Ideal (caminho feliz)](./fluxo-ideal)

---

## 2. 📦 [Testes com Manipulação de Carga via Payload](./teste-carga) (Tamanho de Requisição)
- [Arquivo de Requisição – 5MB](./arquivo-5mb)
- [Arquivo de Requisição – 50MB](./arquivo-50mb)
- [Arquivo de Requisição – 150MB](./arquivo-150mb)

---

## 3. 🔐 [Testes de Robustez no Header](./teste-header) (Headers Malformados e Omissos)
- [Header Faltante](./header-faltante)
- [Header Malformado](./header-malformado)
- [Header Proxy/Segurança](./header-proxy)

---

## 4. 🧱 Testes de Robustez no Corpo da Requisição (Body Incomum ou Inválido)
- [Body com Campos Extras](./teste-body-plus)

---
## 5. 🚦 [Teste de Throttling ou Rate Limiting](./teste-limite-api) (Limites de API)
Avaliação do comportamento da API quando submetida a volume excessivo de requisições, observando:
- Aplicação de políticas de limitação (ex: 429 Too Many Requests)
- Crescimento de tempo de resposta antes do limite
- Estratégias de bypass (headers manipulados, uso de proxy/Tor)

---

## Soluções e Manipulações

### ✅ [Headers Alternativos](./teste-limite-api-h-a):
- Efetivo apenas se o backend confiar nesses headers.: `X-Forwarded-For`, `Client-IP`, `Forwarded`

### ✅ [Proxy com Tor](./teste-limite-api-p-t):
- k6: suporte direto ao Tor via `--proxy-socks5 127.0.0.1:9050`.

