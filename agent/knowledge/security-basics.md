# Fundamentos de Segurança da Informação — Base de Conhecimento GuardAI

## 1. Conceitos Centrais

* **Vulnerabilidade:** Fraqueza ou falha em um sistema, código-fonte, configuração ou processo que pode ser explorada (ex.: consulta SQL concatenada sem sanitização).
* **Ameaça:** Qualquer agente, evento ou circunstância com potencial de explorar uma vulnerabilidade e causar dano (ex.: atacante externo automatizado, *malware*).
* **Risco:** Probabilidade de uma ameaça explorar uma vulnerabilidade multiplicada pelo impacto resultante no negócio ou sistema.

## 2. Tríade CIA (Pilares da Segurança)

* **Confidencialidade:** Garantia de que a informação seja acessada apenas por pessoas ou sistemas autorizados (protegida por criptografia e controle de acesso).
* **Integridade:** Garantia de que os dados não sejam alterados ou destruídos de forma não autorizada (protegida por *hashes*, validação de entrada e consultas parametrizadas).
* **Disponibilidade:** Garantia de que sistemas e dados estejam acessíveis quando necessários (protegida por redundância, *rate limiting* e monitoramento).

## 3. Boas Práticas de AppSec e Infraestrutura

* **Consultas Parametrizadas (*Prepared Statements*):** Separam a estrutura do comando SQL dos dados fornecidos pelo usuário, eliminando *SQL Injection*.
* **Princípio do Menor Privilégio:** Conceder a usuários, serviços e bancos de dados apenas as permissões estritamente necessárias.
* **Defesa em Profundidade:** Aplicar múltiplas camadas de proteção (rede, sistema operacional, aplicação e monitoramento contínuo).
