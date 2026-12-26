# 03 — Cripto-agilidade, envelope 2.0 e CBOM

Projeto Fronteira Assimétrica · dezembro de 2026

## Arquitetura

O domínio usa interfaces (Ports & Adapters): `KemProvider`, `KdfProvider`, `SignatureProvider` e `AeadProvider`. Os adaptadores encapsulam bibliotecas auditadas. Nenhum algoritmo é criado pelo projeto. O envelope abaixo é uma proposta de formato, ainda sem revisão criptográfica; prefira padrões como HPKE (RFC 9180) quando o suporte híbrido atender.

## Envelope 2.0

```json
{
  "header": {
    "schema_version": "2.0", "content_alg": "AES-256-GCM",
    "producer_id": "gw-a", "sig_key_id": "sig-gw-a-01",
    "asset_id": "asset-001", "msg_id": "m-1042", "seq": 1042,
    "ts_utc": "2027-01-15T14:22:00Z", "nonce": "<base64>"
  },
  "ciphertext": "<base64>",
  "auth_tag": "<base64>",
  "signature": "<base64>",
  "key_block": {
    "kem_suite": "HYBRID-X25519-MLKEM768",
    "recipient_key_id": "kem-consumer-01",
    "kem_ciphertext": "<base64>",
    "wrap_nonce": "<base64>",
    "wrapped_dek": "<base64>"
  }
}
```

## Regras de construção

- DEK nova por mensagem ou lote; nonces nunca se repetem sob a mesma chave, inclusive após reinício.
- Serialização canônica (RFC 8785). A AAD do conteúdo é o `header`.
- A assinatura híbrida (Ed25519 + ML-DSA-65) cobre `header`, `ciphertext` e `auth_tag`; as duas precisam ser válidas. O algoritmo vem do cadastro de `sig_key_id`.
- Combinador híbrido padronizado. A chave de envoltura sai de um KDF com contexto que inclui `kem_suite`, `recipient_key_id` e o hash do `header`; esses dados também entram na AAD da envoltura.
- Assinar lotes reduz o custo dos mais de 3 KB de assinatura.

## Ordem de verificação

1. Ler estritamente o formato e rejeitar campos desconhecidos.
2. Conferir allowlist e vínculo entre `producer_id` e `sig_key_id`.
3. Verificar a assinatura.
4. Rejeitar `msg_id` ou `seq` repetido, tolerando a ordem atrasada da fila local dentro de uma janela definida.
5. Obter a classe de retenção no cadastro do consumidor, pelo `asset_id`, e exigir a suíte mínima.
6. Recuperar a DEK, decifrar e registrar a mensagem.

Qualquer falha rejeita e audita, sem fallback. O dado fica na origem e o processo físico continua.

## Política

Assinada, versionada, com anti-rollback e aprovação de duas pessoas. O piso mínimo fica no gateway e no consumidor e não é reduzido remotamente.

## Rotação e armazenamento

A rotação substitui só o `key_block`; conteúdo e assinatura permanecem. Faça também em lote, para alcançar registros nunca acessados. Cópias já capturadas não ganham proteção. No banco, RLS controla acesso, não integridade: mantenha trilha imutável externa.

## CBOM

Para cada serviço: camada, protocolo, algoritmo, local e rotação da chave, prazo de sigilo do dado, biblioteca com versão e status PQC. Formato de referência: CycloneDX.

## Testes de aceitação

| Teste | Resultado esperado |
| --- | --- |
| Alterar cada campo de `header`, conteúdo ou `key_block` | Rejeitado |
| Repetir mensagem válida | Rejeitada |
| Declarar ou usar suíte abaixo do piso | Rejeitada |
| Rotacionar chave | Decifra; assinatura continua válida |
| Derrubar consumidor ou WAN | Sem perda dentro da capacidade da fila |
| Interoperar entre duas implementações | Mesmos bytes canônicos |

## Roadmap

| Período | Entrega |
| --- | --- |
| 2027 | CBOM, interfaces, envelope, requisitos PQC nas RFPs |
| 2027–2028 | Híbrido na fronteira, medido em bancada antes da produção |
| 2029–2030 | Renovação de ativos com suporte nativo e aposentadoria do clássico isolado |

## Prova de conceito

Node.js 24.7 ou superior expõe ML-KEM em `node:crypto`, e o TLS das versões 24.5 ou superiores já oferece `X25519MLKEM768`. Medir tempo de handshake, bytes trafegados, CPU e memória. Até haver medição, nada de afirmar impacto zero.
