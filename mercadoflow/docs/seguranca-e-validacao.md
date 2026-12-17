# MercadoFlow | Segurança, testes e status

## Segurança e privacidade

- Autenticação por conta Google.
- Regras do Firestore com acesso limitado a membros autorizados da casa.
- Importação de XLSX realizada localmente, com limite de tamanho e validação de estrutura.
- Nenhuma macro ou código do arquivo importado é executado.
- OCR de etiqueta processado no próprio aparelho.
- O valor reconhecido pelo OCR exige confirmação humana.
- Chaves e segredos devem permanecer fora do código público e em arquivos de ambiente apropriados.

## Testes documentados

- Lista real de 107 itens importada e utilizada nos testes.
- Inclusão, edição, exclusão e marcação de itens.
- Cálculo de quantidades, preços, subtotais e total dos itens marcados.
- Fluxo de orçamento e dashboard com dados de teste.
- Leitura de etiquetas com OCR, incluindo preço promocional e separação entre reais e centavos.
- Teste offline aprovado em 09/12/2026: criar, editar, marcar e alterar preço sem conexão, com sincronização posterior.

## Limitação conhecida do ambiente de desenvolvimento

No estado documentado em 13/12/2026, o development build dependia do Metro no computador para reabrir o aplicativo após ser fechado sem rede. Essa limitação era do ambiente de teste e não deve ser apresentada como comportamento validado de uma versão publicada.

## Status registrado em 13/12/2026

O aplicativo estava funcional e testado no aparelho da autora. As seguintes etapas ainda constavam como pendentes:

- Build preview final.
- Instalação e teste com segundo usuário.
- Validação do convite e da sincronização entre dois aparelhos.
- Conferência final do nome e ícone no build instalado.
- Preparação para publicação na Google Play.

A publicação na Google Play não estava concluída no relatório de referência. Recursos Premium, anúncios e integração automática com Google Places eram planejamentos, não funcionalidades concluídas.

## Próximas etapas registradas

1. Validar os últimos ajustes de interface e categoria.
2. Gerar e instalar o build preview.
3. Testar login, convite e sincronização com segundo usuário.
4. Preparar os requisitos de publicação na loja.

> Atualize este documento quando novas etapas forem efetivamente testadas. Não marque como concluído algo que ainda esteja apenas planejado.
