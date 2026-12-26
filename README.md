# Fronteira Assimétrica — PQC e cripto-agilidade em OT/IT

Projeto Fronteira Assimétrica · dezembro de 2026

## O que é

Estudo técnico e arquitetura de referência para preparar a integração OT/IT para a criptografia pós-quântica sem colocar carga no ciclo de controle. A ideia central é aplicar o híbrido na fronteira (IDMZ e nível 4) e manter os algoritmos trocáveis.

## Estado

Proposta em desenvolvimento. O simulador é ilustrativo e não executa criptografia. O formato de envelope não passou por revisão criptográfica independente. Não há medições publicadas nem validação em planta. **Não use em produção.**

## Limites

O estudo não cobre detecção de intrusão, proteção de comandos IT → OT, identidade, resposta a incidentes nem ataques assistidos por IA. Não substitui uma análise de risco segundo a ISA/IEC 62443.

## Conteúdo

```text
README.md
docs/01-base-tecnica.md
docs/02-fronteira-ot-it.md
docs/03-envelope-e-cbom.md
simulador/index.html
```

Próximas entregas: prova de conceito em TypeScript com híbrido real, exemplo de CBOM com dados fictícios e resultados dos testes de aceitação.

## Contribuições e dados

Contribuições são bem-vindas por issues. Não envie chaves, senhas, endereços de rede, nomes de empresas, identificadores de ativos ou dados de plantas reais. Todos os exemplos são fictícios.
