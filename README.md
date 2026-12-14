# GuardAI — Agente Inteligente para Cibersegurança e Análise de Vulnerabilidades

Projeto desenvolvido para o **Bootcamp Santander Cibersegurança (DIO)**, especializando o **DIO Agent** em um mentor de Segurança de Aplicações (AppSec) e Análise de Vulnerabilidades por meio de engenharia de contexto em Markdown.

---

## 1. Especialização Criada e Motivação

O agente foi especializado para atuar como **GuardAI**, um analista sênior de AppSec que **não entrega respostas impulsivas ou comandos genéricos**. Em vez disso, ele investiga o contexto do ambiente antes de agir, avalia **probabilidade, impacto (Tríade CIA) e severidade**, referencia a matriz **MITRE ATT&CK** e orienta a correção segura.

## 2. Arquivos Criados e Alterados

* `skills/vulnerability-analysis/SKILL.md`: Roteiro operacional com regras obrigatórias de coleta de contexto, formato padronizado de avaliação de risco e diretrizes defensivas.
* `skills/vulnerability-analysis/README.md`: Documentação humana explicando o propósito e os casos de uso da *skill*.
* `agent/knowledge/security-basics.md`: Base de conhecimento estruturada sobre vulnerabilidade, ameaça, risco, Tríade CIA e boas práticas de AppSec (consultas parametrizadas e menor privilégio).
* `agent/persona.md`: Ajuste de identidade para incorporar o perfil de mentor especialista em AppSec.
* `AGENTS.md`: Registro da *skill* `vulnerability-analysis` na tabela de roteamento do agente.

## 3. Como Executar no Harness (Hermes) e Melhoria Implementada

1. Clonar o repositório e abrir o terminal na pasta raiz do projeto.
2. Iniciar o *harness* com o comando `hermes` dentro do diretório do projeto para carregar automaticamente `AGENTS.md`, `agent/persona.md`, `agent/knowledge/` e `skills/`.
3. **Melhoria escolhida:** Padronização obrigatória da saída de análise (Vulnerabilidade + MITRE ATT&CK + Probabilidade + Impacto CIA + Severidade + Remediação), permitindo comparar diferentes falhas (como *SQL Injection* em `app.py` ou exposição de servidor Ubuntu) com critérios objetivos e reproduzíveis.
