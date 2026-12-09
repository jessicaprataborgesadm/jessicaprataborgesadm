# RADAR Digital | Gestão Antecipada de Produto e Governança Industrial

> **Case desenvolvido no contexto da atuação profissional no Grupo Boticário.** Esta publicação é uma apresentação independente de portfólio, não um produto oficial nem uma comunicação institucional da empresa. Todos os nomes, pessoas, unidades, linhas, produtos, SKUs, identificadores, datas e registros do ambiente demonstrativo são fictícios e sintéticos.

O **RADAR Digital** é uma aplicação web concebida para estruturar o registro, a triagem e o acompanhamento de problemas e oportunidades de melhoria relacionados ao design de produtos, componentes e embalagens em ambiente industrial. A solução reúne informações operacionais, evidências visuais, responsáveis e prazos em um fluxo único de governança.

---

![Capa do RADAR Digital](assets/screenshots/radar-digital-capa.svg)

## Visão executiva

O projeto surgiu da necessidade de tornar mais organizado e rastreável o fluxo de Gestão Antecipada de Produto (*Early Product Management — EPM*). A proposta foi oferecer à operação uma forma simples de registrar ocorrências e ideias de melhoria observadas no dia a dia, enquanto as áreas técnicas e de governança recebem informações estruturadas para avaliar, priorizar e acompanhar cada solicitação.

A aplicação foi concebida como um Web App serverless sobre Google Workspace, com interface própria, lógica de negócio modular em Google Apps Script, persistência em Google Sheets, repositório de evidências no Google Drive e notificações por e-mail com ficha executiva em PDF.

## Galeria de telas

As capturas abaixo mostram o fluxo demonstrativo, com dados e identidades anonimizados.

| 1. Novo registro | 2. Continuação do formulário |
|---|---|
| ![Novo registro](assets/screenshots/01_novo_registro.jpg) | ![Continuação do formulário](assets/screenshots/02_formulario_continuacao.jpg) |

| 3. Meus relatos | 4. Avaliação de governança |
|---|---|
| ![Meus relatos](assets/screenshots/03_meus_relatos.jpg) | ![Avaliação de governança com menu](assets/screenshots/04_avaliacao_governanca_menu.jpg) |

| 5. Avaliação de governança | 6. Painel de governança |
|---|---|
| ![Avaliação de governança](assets/screenshots/05_avaliacao_governanca.jpg) | ![Painel de governança](assets/screenshots/06_painel_governanca.jpg) |

## O problema que o projeto aborda

A documentação de concepção identificou duas limitações no cenário de referência:

- Ferramentas de cálculo orientadas a grandes investimentos fabris não atendiam bem à rotina diária de registro e acompanhamento de ocorrências.
- Fichas e planilhas isoladas exigiam duplicação manual e dificultavam a consolidação do histórico, a consulta dos registros e a visualização dos prazos.

A documentação também registra uma lacuna histórica: não havia evidência suficiente para afirmar exatamente como todas as ocorrências eram encaminhadas antes da proposta. Por isso, esta apresentação não presume que um canal específico tenha sido substituído.

## A solução

O RADAR Digital organiza o fluxo em uma aplicação com duas perspectivas complementares:

- **Solicitante / Operação:** registra um problema ou uma ideia de melhoria, informa o item e o contexto, classifica impactos e riscos, descreve o cenário atual e a proposta de mudança e anexa imagens de antes e depois.
- **Governança / Áreas técnicas:** consulta um backlog centralizado, acompanha o ciclo de vida, define responsáveis, registra custo estimado e próxima ação, atualiza o status e acompanha prazos.

## Minha atuação no projeto

A documentação técnica registra participação ponta a ponta na concepção e desenvolvimento da aplicação, incluindo estruturação do fluxo, modelagem das bases, construção da interface, organização modular do Apps Script, implementação das regras de negócio, testes funcionais e documentação de handover.

Principais entregas:
- Estruturação de um fluxo digital de registro e governança de alterações de produto.
- Modelagem de uma base operacional e uma base de usuários no Google Sheets.
- Desenvolvimento de interface web com formulários parametrizados, rascunhos, consulta de relatos e painel de governança.
- Implementação de controle de acesso por perfil e validação de autoria no back-end.
- Integração nativa entre Apps Script, Sheets, Drive, People API (serviço avançado opcional) e MailApp.
- Automação de identificadores, prazos de SLA, geração de PDF e notificações por e-mail.

## Funcionalidades implementadas na versão auditada

| Área | Entrega | Situação |
|---|---|---|
| Identificação | Recuperação da identidade da sessão Google e consulta/sincronização da base de usuários | Implementada |
| Acesso | Separação de permissões entre solicitante e governança, validada também no servidor | Implementada |
| Registro | Formulário parametrizado, classificação do relato, perdas físicas e riscos | Implementada |
| Rascunho | Salvamento, consulta, edição e lançamento definitivo de rascunhos | Implementada |
| Integridade | Bloqueio de edição após lançamento definitivo, com validação no front-end e back-end | Implementada |
| Governança | Backlog consolidado, filtros, responsável, custo estimado e próxima ação | Implementada |
| SLA | Prazo de 7 dias corridos por etapa, com atualização e sinalização de vencimento | Implementada |
| Evidências | Upload e vínculo de fotos de antes e depois ao identificador do relato | Implementada |
| Comunicação | Ficha executiva em PDF no lançamento e avisos de mudança de status por e-mail | Implementada |
| Dashboard executivo | Aba prevista na estrutura, mas ainda em placeholder na versão auditada | Planejada |

O fluxo de status documentado contempla: **Rascunho, Aguardando Análise, Em Análise Técnica, Em Comitê/GT, Em Execução, Concluído, Reprovado, Cancelado e Vencido**. O status Vencido é aplicado automaticamente quando o prazo expira.

## Resultados e valor entregue

A versão auditada demonstra resultados funcionais e operacionais qualitativos:

1. **Centralização:** os relatos passam a ser registrados em uma base estruturada, com identificador sequencial único.
2. **Padronização:** os campos de identificação, caracterização do problema, riscos, cenário atual e proposta de mudança seguem uma estrutura comum.
3. **Rastreabilidade:** o identificador conecta o registro às evidências visuais e ao histórico de status e prazos.
4. **Visibilidade de andamento:** a governança acompanha a fila, os responsáveis, a próxima ação e a situação do SLA.
5. **Comunicação consistente:** geração de ficha executiva em PDF e envio de notificações automáticas nas transições relevantes.
6. **Controle de acesso:** as visões de solicitante e governança são separadas por perfil, com verificações no servidor.

### Resultados quantitativos: transparência sobre o que foi medido

A documentação não apresenta medições históricas que permitam afirmar redução percentual de tempo, retrabalho ou custo, nem economia financeira efetivamente capturada. Assim, os ganhos acima são apresentados como **resultados funcionais e benefícios operacionais qualitativos**, não como métricas financeiras comprovadas.

## Escopo financeiro: implementado x planejado

A estrutura de dados já contempla campos para perda financeira mensal, custo da solução e payback. Porém, na versão auditada, as fórmulas financeiras, a projeção de 12 meses e a priorização por Curva de Pareto ainda estavam especificadas como evolução futura, sem cálculo implementado no código.

O que está implementado no cálculo operacional é a conversão de horas/minutos de parada em minutos totais e o cálculo/controle do prazo de SLA. **Esta publicação não afirma que o RADAR já calcula economia financeira ou payback.**

## Arquitetura em alto nível

```mermaid
flowchart LR
    U[Operação / Governança] --> UI[Interface Web\nHTML5 · CSS3 · JavaScript · Bootstrap]
    UI -->|google.script.run\nRPC assíncrono| GAS[Google Apps Script\ncamada de aplicação modular]
    GAS --> S[Google Sheets\nBase_Dados · Base_Usuarios]
    GAS --> D[Google Drive\nevidências visuais]
    GAS --> M[MailApp / Utilities\nPDF · notificações]
    GAS --> P[People API\nserviço avançado opcional]
```

A comunicação da interface com o back-end ocorre por `google.script.run`, mecanismo RPC nativo do Apps Script. A solução também utiliza serviços nativos como `SpreadsheetApp`, `DriveApp`, `MailApp`, `HtmlService`, `Utilities` e `Session`.

**Precisão técnica sobre APIs:** a auditoria do código não identificou consumo de APIs REST externas por `UrlFetchApp.fetch`, chamadas HTTP customizadas, Bearer Tokens ou API Keys. A integração com People API é feita pelo serviço avançado do Google, e não deve ser descrita como desenvolvimento ou consumo genérico de APIs REST externas.

## Tecnologias

- **Back-end e automação:** Google Apps Script, JavaScript (ES6+).
- **Interface:** HTML5, CSS3, Bootstrap 5.3.
- **Dados:** Google Sheets (persistência estruturada em duas bases).
- **Arquivos:** Google Drive (armazenamento de evidências).
- **Identidade:** sessão Google Workspace e serviço avançado People API, quando disponível.
- **Comunicação:** `google.script.run`, MailApp e geração de PDF com Utilities.

## Dados demonstrativos

A pasta [`demo-data/`](demo-data/) contém duas bases fictícias para ilustrar o modelo de dados: `Base_Dados_Demo.csv` e `Base_Usuarios_Demo.csv`. Os registros, nomes, produtos, códigos, unidades e datas foram criados para demonstração e não representam dados operacionais da empresa.

## Privacidade e limites desta publicação

- O projeto é atribuído à experiência profissional no Grupo Boticário, mas esta página é uma publicação independente de portfólio e não representa produto oficial, endosso ou comunicação institucional.
- A demonstração utiliza somente dados sintéticos e não contém dados reais de colaboradores, produtos, linhas, fornecedores ou unidades.
- Não são publicados IDs de planilhas ou pastas, URLs de implantação, credenciais, tokens, imagens corporativas ou documentação de infraestrutura interna.
- O código-fonte integral do ambiente corporativo não é incluído nesta versão pública. A auditoria recomenda evitar a exposição de regras e implementação proprietárias; esta vitrine apresenta arquitetura, fluxo, resultados e dados fictícios.
- A configuração de compartilhamento de imagens no módulo original deve ser revista antes de qualquer reutilização: arquivos configurados como “qualquer pessoa com o link” não devem conter informações internas ou pessoais.

## Documentação

- [Arquitetura e integrações](docs/arquitetura-e-integracoes.md)
- [Resultados, escopo e roadmap](docs/resultados-e-roadmap.md)
- [Modelo conceitual de dados](docs/modelo-conceitual-dados.md)
- [Privacidade e publicação](docs/privacidade-e-publicacao.md)
- [Como explorar a demonstração](docs/como-explorar-demo.md)

---

**RADAR Digital** · Case de automação, governança de produto e melhoria de processos industriais.
