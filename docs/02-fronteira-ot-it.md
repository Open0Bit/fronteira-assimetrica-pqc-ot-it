# 02 — Fronteira OT/IT

Projeto Fronteira Assimétrica · dezembro de 2026

## Princípio

**Não executar PQC no caminho determinístico do controle.** Concentrar o híbrido na fronteira, em hardware com folga, e exigir raiz de confiança resistente a quântico nos próximos ativos. Verificar assinatura de firmware no boot ou na atualização não faz parte do ciclo de controle.

Restrições do legado: determinismo e watchdog, vida útil de 15 a 30 anos, protocolos sem criptografia nativa e janelas de parada raras.

## Por camada

| Nível | Ativos | Ação PQC |
| --- | --- | --- |
| 0–1 | Sensores, inversores, CLPs, relés | Nada no ciclo de controle; requisitos de firmware assinado na compra |
| 2 | IHM, SCADA, engenharia | Inventário de certificados e algoritmos (CBOM) |
| 3 | MES, historiador, coletores | Interfaces criptográficas e envelope versionado |
| 3.5 | Gateways e brokers na IDMZ | Envelope, política mínima e TLS 1.3 híbrido |
| 4 | APIs, banco, analytics, automações | Verificação, rotação de chaves, KMS/HSM |

Protocolos de energia (IEC 61850 e 60870-5-104) têm a série IEC 62351 como referência de segurança.

## Fronteira

- Transporte do gateway ao consumidor: TLS 1.3 com `X25519MLKEM768`, sem aceitar apenas grupos clássicos.
- Chaves em TPM ou HSM; gateway redundante; fila local quando o destino rejeitar ou cair.
- Falha criptográfica nunca para o processo físico. Malha de controle e função de segurança não dependem deste canal.
- **Data diode:** o handshake TLS precisa de ida e volta. Em fluxo de sentido único, cifrar na aplicação com o envelope, ou terminar o protocolo de cada lado com proxies.

## Premissas de segurança não cobertas aqui

O estudo supõe segmentação por zonas e conduítes (ISA/IEC 62443), controle de acesso e gestão de mudanças já existentes. Ele não os projeta nem os valida, e não afirma que os níveis 0–2 estejam protegidos.
