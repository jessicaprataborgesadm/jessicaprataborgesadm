# MercadoFlow | Lista de compras compartilhada

Aplicativo mobile para organizar compras compartilhadas, acompanhar o orçamento durante a compra e consultar o histórico de gastos.

> Projeto idealizado e desenvolvido por Jéssica Prata Borges. Este repositório apresenta a documentação do produto e das decisões técnicas. As imagens da aplicação serão adicionadas posteriormente.

## Visão geral

O MercadoFlow nasceu de uma necessidade cotidiana: manter uma lista de compras sincronizada entre duas pessoas e acompanhar os gastos sem depender de papéis, planilhas separadas ou mensagens. A proposta evoluiu para um aplicativo com lista compartilhada em tempo real, orçamento, histórico, dashboard analítico, importação de planilhas e leitura de preços por câmera.

**Problema:** listas compartilhadas se desatualizam facilmente e o controle do orçamento costuma acontecer somente depois da compra.

**Solução:** uma lista única, compartilhada por membros de uma casa, com atualização em tempo real e informações de preço e orçamento disponíveis durante a compra.

## Funcionalidades

### Lista e colaboração
- Login com conta Google.
- Criação de uma casa e entrada de outro membro por código de convite.
- Lista compartilhada com sincronização em tempo real.
- Inclusão, edição, exclusão e marcação de itens comprados.
- Organização por categorias.
- Quantidade, preço unitário opcional e subtotal por item e seção.
- Classificação de itens como Essencial ou Supérfluo.

### Orçamento e análise
- Definição de meta de gasto.
- Acompanhamento do total dos itens marcados, saldo restante e percentual utilizado.
- Histórico de compras finalizadas compartilhado entre os membros.
- Dashboard com gastos por categoria, Top 5 itens, essencial versus supérfluo, variação de preços e evolução mensal.

### Importação e câmera
- Importação local de arquivos XLSX, com validação de estrutura e limite de tamanho.
- Leitura de etiquetas de preço por OCR no próprio aparelho.
- Confirmação humana do valor reconhecido antes de salvar.

### Experiência e conectividade
- Operações da lista disponíveis offline a partir do último estado sincronizado.
- Sincronização posterior quando a conexão retorna.
- Área de ofertas comunitárias planejada para compartilhar promoções informadas pelos próprios usuários.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Aplicativo | Expo, React Native, TypeScript |
| Navegação | Expo Router |
| Autenticação | Firebase Authentication e Google Sign-In nativo |
| Dados em nuvem | Cloud Firestore |
| Persistência offline | React Native Firebase / persistência nativa do Firestore |
| Câmera e OCR | Expo Camera e ML Kit |
| Importação de planilhas | Document Picker e SheetJS (XLSX) |
| Interface | Lucide React Native e React Native SVG |
| Build | EAS Build |

## Arquitetura em alto nível

```mermaid
flowchart TD
    A[Aplicativo React Native] --> B[Firebase Authentication]
    A --> C[Cloud Firestore]
    A --> D[Processamento local]
    D --> E[OCR com ML Kit]
    D --> F[Leitura e validação de XLSX]
    C --> G[Casa e membros]
    C --> H[Lista compartilhada]
    C --> I[Histórico e ofertas]
    A --> J[Dashboard e orçamento]
```

## Decisões técnicas relevantes

- **Sincronização em tempo real:** Firestore foi escolhido para compartilhar a lista entre membros sem construir um servidor próprio nesta etapa.
- **Autenticação nativa:** o fluxo de login Google foi ajustado para usar o SDK nativo e autenticar no Firebase.
- **Offline:** a persistência nativa do Firestore foi adotada para manter operações da lista disponíveis sem conexão e sincronizar posteriormente.
- **OCR local:** a leitura de etiquetas acontece no aparelho. A foto não precisa ser enviada a um servidor e o preço reconhecido sempre passa por confirmação da pessoa.
- **Importação segura:** o arquivo XLSX é lido localmente, com validações de estrutura e sem execução de macros ou código.
- **Regras de acesso:** as regras do Firestore restringem operações aos membros autorizados da casa e aos dados correspondentes.

Mais detalhes em [Decisões técnicas](docs/decisoes-tecnicas.md) e [Segurança e validação](docs/seguranca-e-validacao.md).

## Evidências e imagens

As imagens serão adicionadas nesta pasta posteriormente. Os espaços abaixo indicam as telas que documentarão o fluxo do aplicativo.

| Tela | Imagem |
|---|---|
| Lista compartilhada | A adicionar |
| Dashboard de gastos | A adicionar |
| Importação de planilha | A adicionar |
| Leitura de preço por câmera | A adicionar |
| Perfil e casa compartilhada | A adicionar |

## Status do projeto

A documentação de referência registra que, em **13/12/2026**, o aplicativo estava funcional e testado no aparelho da autora. O teste offline havia sido aprovado e as principais funcionalidades estavam implementadas.

Naquela data, ainda estavam previstas etapas de build preview, validação do convite e sincronização com um segundo usuário e preparação para publicação na Google Play. Portanto, este repositório não afirma que o aplicativo já foi publicado na loja.

## Meu papel no projeto

Atuei na concepção do produto, definição das funcionalidades e regras de negócio, decisões de experiência do usuário, escolha e integração da stack, condução do desenvolvimento com apoio de ferramentas de programação assistida por IA, testes em aparelho real, investigação de falhas e validação das correções.

O uso de IA foi conduzido por mim: defini os problemas, forneci contexto, avaliei as alterações, testei o comportamento e decidi o que deveria ser mantido ou corrigido.

## Aprendizados demonstrados

- Desenvolvimento mobile com integração de serviços nativos e em nuvem.
- Modelagem de dados e regras de acesso.
- Sincronização em tempo real e estratégia offline-first.
- Processamento local de arquivos e OCR.
- Validação funcional em dispositivo real.
- Tomada de decisão de produto com foco em privacidade, segurança e usabilidade.

---

**Autora:** Jéssica Prata Borges  
**GitHub:** [@jessicaprataborgesadm](https://github.com/jessicaprataborgesadm)  
**LinkedIn:** [Perfil profissional](https://www.linkedin.com/in/j%C3%A9ssica-borges-5a5a01331/)
