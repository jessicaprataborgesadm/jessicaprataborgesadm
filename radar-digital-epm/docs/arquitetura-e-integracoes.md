# Arquitetura e integrações — RADAR Digital

## Visão arquitetural

A aplicação foi concebida como um Web App serverless sobre Google Workspace. A interface HTML/JavaScript envia chamadas assíncronas para funções do Apps Script por `google.script.run`; o back-end utiliza serviços do próprio ecossistema Google para persistência, arquivos, identidade e notificações.

## Componentes e responsabilidades

| Componente lógico | Responsabilidade |
|---|---|
| Interface de operação | Formulário, seleção parametrizada, rascunho, consulta de relatos e envio de evidências |
| Interface de governança | Consulta do backlog, filtros, avaliação, responsável, custo estimado e próxima ação |
| Serviço de usuários | Identificação da sessão Google, consulta da base de usuários e enriquecimento opcional de perfil |
| Serviço de relatos | Criação, consulta, edição de rascunhos, lançamento definitivo e cancelamento autorizado |
| Serviço de governança | Autorização por perfil, atualização de status e cálculo/verificação de SLA |
| Serviço de arquivos | Recebimento de imagens codificadas em Base64 e gravação no Drive |
| Serviço de comunicação | Geração de ficha PDF e envio de notificações por e-mail |
| Persistência | Duas abas estruturadas no Google Sheets: registros e usuários |

## Integrações identificadas

| Integração | Mecanismo | Uso identificado |
|---|---|---|
| Google Sheets | `SpreadsheetApp` | Leitura, inserção e atualização de registros e perfis |
| Google Drive | `DriveApp` | Armazenamento e recuperação de imagens de evidência |
| Google Mail | `MailApp` | Envio de ficha executiva e notificações de alteração de status |
| Google Workspace Session | `Session` | Recuperação do e-mail da sessão autenticada |
| Google People API | Serviço avançado do Apps Script | Enriquecimento opcional de nome, foto e identificador de perfil |
| Front-end / back-end | `google.script.run` | Chamadas assíncronas de funções server-side com callbacks de sucesso e falha |
| HTML e PDF | `HtmlService` / `Utilities` | Renderização de templates e geração de documento PDF |

## O que não foi identificado

A análise do código fornecido não encontrou:
- chamadas externas via `UrlFetchApp.fetch()` ou `UrlFetchApp.fetchAll()`;
- endpoints REST próprios que retornem JSON (`doGet` roteia páginas HTML e não foi identificado `doPost` como API);
- headers de autenticação Bearer ou API Keys;
- integração direta com SAP ou outros ERPs.

Portanto, a competência demonstrada por este projeto é **integração entre serviços do Google Workspace e comunicação cliente-servidor via Apps Script**, e não consumo de APIs REST externas.

## Fluxo de dados

```mermaid
sequenceDiagram
    actor O as Solicitante
    participant UI as Interface Web
    participant GS as Google Apps Script
    participant S as Google Sheets
    participant D as Google Drive
    actor G as Governança
    participant E as MailApp / PDF

    O->>UI: Acessa e preenche o registro
    UI->>GS: obterUsuarioLogado()
    GS->>S: Consulta/sincroniza Base_Usuarios
    GS-->>UI: Retorna dados de sessão e perfil
    O->>UI: Informa ocorrência e envia imagens
    UI->>GS: Salvar rascunho ou lançar relato
    GS->>D: Armazena evidências antes/depois
    GS->>S: Grava identificador, dados, links e status
    GS->>E: Gera ficha PDF e envia e-mail
    G->>UI: Consulta painel de governança
    UI->>GS: Busca/atualiza relatos
    GS->>S: Aplica regras de perfil e SLA
    GS->>E: Notifica mudança de status
```

## Modelo de persistência

- `Base_Dados`: 28 campos que cobrem identificação, contexto do item, perdas físicas, riscos, descrição antes/depois, campos financeiros, status, responsável, próxima ação, links de evidência e data-base do SLA.
- `Base_Usuarios`: 5 campos para e-mail, nome, matrícula, perfil de acesso e último acesso.

A leitura por cabeçalho reduz a dependência de posições fixas de colunas e ajuda a manter a operação resiliente a reorganizações da planilha.

## Nota de segurança

O módulo original de Drive utiliza compartilhamento `ANYONE_WITH_LINK` para imagens. Antes de reutilizar a lógica em qualquer ambiente com informação não pública, esse comportamento deve ser substituído por uma política restritiva de acesso e validado com a governança de segurança. A versão pública não inclui IDs de pastas ou arquivos reais.
