# 01 — Base técnica PQC

Projeto Fronteira Assimétrica · dezembro de 2026

## Premissa e escopo

Não há data consensual para um computador quântico criptograficamente relevante. Sistemas industriais projetados hoje podem operar por décadas, e dados capturados agora podem ser decifrados depois (*Harvest Now, Decrypt Later*, HNDL).

Este estudo trata **somente de prontidão PQC e cripto-agilidade**. Detecção de intrusão, proteção de comandos, identidade, resposta a incidentes e ataques assistidos por IA ficam fora.

## Ameaça

- **Shor:** quebraria RSA, DH e curvas elípticas em um computador quântico relevante.
- **Grover:** ganho quadrático teórico em busca exaustiva, difícil de paralelizar. AES-256 é a escolha para longo prazo; isso não significa que AES-128 esteja quebrado.
- **HNDL:** a captura passiva em regra não é detectável. A proteção precisa estar ativa antes.

**Regra de priorização:** se prazo de sigilo + tempo de migração superar o tempo estimado até a ameaça, o dado é urgente.

## Padrões

| Referência | Algoritmo | Uso |
| --- | --- | --- |
| FIPS 203 | ML-KEM | Estabelecimento de chave |
| FIPS 204 | ML-DSA | Assinatura |
| FIPS 205 | SLH-DSA | Assinatura baseada em hash |
| SP 800-208 | LMS e XMSS | Assinatura com estado, para firmware |

Acompanhar: HQC (KEM selecionado em 2025) e FN-DSA (FIPS 206), ainda sem padrão final na última verificação. O [NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final) define a transição, com marcos em 2030 e 2035; confira a tabela vigente antes de citar prazos.

## Tamanhos

| Algoritmo | Chave pública | Texto cifrado ou assinatura |
| --- | --- | --- |
| X25519 | 32 B | 32 B |
| Ed25519 | 32 B | 64 B |
| ML-KEM-768 | 1.184 B | 1.088 B |
| ML-DSA-65 | 1.952 B | 3.309 B |
| SLH-DSA-128s | 32 B | 7.856 B |

Ultrapassar o MTU de 1.500 B gera mais segmentos TCP. O efeito em latência, buffers e enlaces restritos deve ser medido; o tamanho sozinho não prova estouro de watchdog.

## Modo híbrido

`X25519 + ML-KEM-768` mantém o sigilo enquanto ao menos um dos dois resistir, desde que o combinador seja padronizado. Protege a troca de chaves; a autenticação precisa de tratamento próprio.
