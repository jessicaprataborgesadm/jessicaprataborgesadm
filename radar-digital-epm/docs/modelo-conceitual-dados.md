# Modelo conceitual de dados

A estrutura analisada utiliza duas abas no Google Sheets. A publicação de portfólio descreve o modelo em nível conceitual e fornece apenas bases fictícias na pasta `demo-data/`.

## Base_Dados — 28 campos

Os campos podem ser entendidos em seis grupos:

1. **Identificação do relato:** ID sequencial, data/hora de abertura e solicitante.
2. **Contexto operacional:** site/unidade, fábrica/área, linha, recurso e identificação do produto/item.
3. **Caracterização:** componente afetado, classificação do relato, tipo de problema, fase do produto e descrição do cenário atual e da proposta.
4. **Impacto operacional e risco:** quantidades de refugo, tempo de parada, retrabalho e riscos físicos.
5. **Avaliação e governança:** campos financeiros, status, responsável técnico e próxima ação/prazo.
6. **Evidências e ciclo de vida:** links de fotos antes/depois e data-base para cálculo do SLA.

## Base_Usuarios — 5 campos

| Campo conceitual | Finalidade |
|---|---|
| E-mail | Identificar a conta do usuário |
| Nome | Exibir o nome no aplicativo |
| Matrícula | Referência de cadastro, quando disponível |
| Perfil | Diferenciar solicitante e governança |
| Último acesso | Registrar a última utilização identificada |

## Identificadores de demonstração

Os exemplos utilizam identificadores `RAD-2026-XXX`, nomes de usuários fictícios, e-mails sob o domínio reservado `.invalid`, produtos demonstrativos e unidades simuladas. Esses valores não correspondem ao cadastro operacional da empresa.

## Nota sobre campos financeiros

A presença de colunas de perda financeira, custo da solução e payback na estrutura de dados não significa que os respectivos cálculos estejam implementados. Na versão auditada, as fórmulas financeiras permaneciam como especificação futura.
