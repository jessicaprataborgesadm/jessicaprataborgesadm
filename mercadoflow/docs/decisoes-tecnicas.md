# MercadoFlow | Decisões técnicas e arquitetura

Este documento registra as principais decisões técnicas descritas durante o desenvolvimento do MercadoFlow.

## Stack

- Expo, React Native e TypeScript
- Expo Router
- Firebase Authentication
- Google Sign-In nativo
- Cloud Firestore
- React Native Firebase para persistência offline nativa
- Expo Camera e ML Kit para OCR
- Document Picker e SheetJS para importação XLSX
- Lucide React Native e React Native SVG
- EAS Build

## Decisões e motivos

### 1. Expo e React Native
A escolha permitiu desenvolver a experiência mobile com uma base JavaScript/TypeScript e reduzir a complexidade inicial de manter implementações nativas separadas.

### 2. Firestore em tempo real
O Firestore atende à necessidade central de duas pessoas visualizarem e alterarem a mesma lista. A estrutura contempla casa, membros, lista, histórico e ofertas.

### 3. Login Google nativo
Após dificuldades com o fluxo OAuth pelo navegador e esquema de URI personalizado, foi adotado o SDK nativo de Google Sign-In. O token de identidade é utilizado no fluxo de autenticação com Firebase.

### 4. Persistência offline
A persistência local nativa do Firestore foi adotada porque o SDK JavaScript não atendia completamente à necessidade de persistência offline no ambiente React Native utilizado. A solução manteve a experiência de autenticação e integrou a camada nativa de dados.

### 5. OCR no dispositivo
O ML Kit realiza o reconhecimento de texto no aparelho. O valor sugerido é apresentado para conferência e correção pela pessoa antes de ser salvo. Essa decisão evita enviar a foto da etiqueta para um serviço remoto.

### 6. Importação XLSX local
A importação utiliza Document Picker e SheetJS. O arquivo é limitado a 5 MB, validado quanto a linhas e colunas e processado localmente. Macros e código não são executados.

### 7. Regras do Firestore
As regras foram desenhadas para limitar leitura e escrita aos membros autorizados e aos dados correspondentes à casa. O princípio adotado foi conceder apenas as operações necessárias.

## Fluxo simplificado

1. A pessoa autentica com Google.
2. Cria uma casa ou entra por código de convite.
3. O aplicativo lê e atualiza os dados da lista no Firestore.
4. As alterações são refletidas entre membros em tempo real.
5. Quando offline, as operações suportadas são mantidas localmente e sincronizadas quando a conexão retorna.
6. O dashboard utiliza o histórico de compras para apresentar os indicadores.

## Observação

Este documento descreve a arquitetura conforme o relatório de desenvolvimento. Não substitui o código-fonte nem uma auditoria independente de segurança.
