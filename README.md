# DIO Agent - Especialização em Cibersegurança

## Sobre o projeto

Este projeto apresenta uma especialização do DIO Agent voltada à análise de vulnerabilidades e segurança de aplicações.

O objetivo é transformar o agente em um assistente especializado em AppSec, capaz de identificar falhas, avaliar riscos e orientar correções.

## Especialização desenvolvida

**Vulnerability Analysis**

A skill permite:
- Identificar vulnerabilidades.
- Avaliar impacto e probabilidade.
- Classificar severidade.
- Recomendar correções.
- Orientar testes de validação.

## Estrutura

- `skills/vulnerability-analysis/SKILL.md`: instruções da especialização.
- `agent/knowledge/security-basics.md`: base de conhecimento.
- `lab/app.py`: laboratório de SQL Injection.
- `AGENTS.md`: registro das habilidades do agente.

## Tecnologias e referências

- DIO Agent
- Hermes
- Python
- SQLite
- OWASP
- MITRE ATT&CK

## Funcionamento

A especialização utiliza arquivos de instruções e conhecimento para orientar o comportamento do agente, sem treinamento de um novo modelo.

## Laboratório

O arquivo `lab/app.py` apresenta uma implementação vulnerável a SQL Injection e uma versão corrigida com consultas parametrizadas.

## Projeto educacional

Desenvolvido como atividade prática da DIO.

Projeto-base: https://github.com/digitalinnovationone/dio-agent
