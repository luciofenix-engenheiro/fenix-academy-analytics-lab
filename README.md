# Fênix Academy Lab | Jornada de compra simulada

> **Laboratório didático, não é uma loja de verdade.** Todos os eventos usam o prefixo `lab_` e não representam vendas ou clientes reais.

## Objetivo

Praticar implementação de mensuração web com Google Tag Manager (GTM), Google Analytics 4 (GA4), `dataLayer`, teste de disparo e apresentação dos resultados.

## O que este repositório contém

- `index.html`: uma página estática com quatro ações de teste.
- `dados_simulados.csv`: base fictícia para treinar um dashboard no Data Studio (antigo Looker Studio).

## Eventos didáticos

| Etapa | Evento enviado ao dataLayer | O que simula |
|---|---|---|
| Visualização de produto | `lab_view_item` | Abrir detalhes |
| Adição ao carrinho | `lab_add_to_cart` | Interesse de compra |
| Início do checkout | `lab_begin_checkout` | Começo da finalização |
| Finalização simulada | `lab_complete_order` | Fim de um fluxo fictício, **não** uma venda real |

O navegador executa `dataLayer.push({event: 'lab_...', lab_environment: 'training', ...})` em cada ação. Isso **não envia sozinho** os eventos ao Analytics.

## Roteiro de validação (a realizar pelo estudante)

1. Criar ou concluir **propriedade GA4 própria** e fluxo Web, obtendo um ID `G-...` próprio. Não usar o GA4 demonstrativo do Google.
2. Instalar no `index.html` os **dois trechos oficiais** do *seu* contêiner GTM, nos locais indicados nos comentários HTML. Não inserir scripts desconhecidos.
3. Hospedar a página de modo controlado, por exemplo em um **novo repositório público específico para o laboratório** no GitHub Pages. Nunca publicar código da infraestrutura privada da Fênix.
4. No GTM, criar a **Tag do Google** apontando para seu ID `G-...` e um acionador adequado para inicialização do site.
5. Criar um acionador **Evento personalizado** com o valor exato `lab_add_to_cart`.
6. Criar uma tag **Google Analytics: evento do GA4**, com o mesmo ID de destino e nome do evento `lab_add_to_cart`, associada ao acionador personalizado.
7. No GTM, clicar **Visualizar** e abrir a URL do laboratório no **Tag Assistant**; clicar no botão correspondente e conferir que a tag dispara.
8. Conferir o mesmo evento no **GA4 > Administrador > DebugView** ou no relatório em tempo real, observando as condições de consentimento e atualização.
9. Registrar capturas de tela **sem e-mails pessoais, IDs sensíveis ou dados privados de clientes**; acrescentar ao repositório uma seção de resultados reais.
10. Só descrever no currículo como **evento implementado e validado** depois de completar os passos 7 e 8.

## Dados fictícios e dashboard

Importar `dados_simulados.csv` para uma planilha Google; criar um relatório no Data Studio com sessões por canal, compras simuladas e receita fictícia. Identificar explicitamente toda fonte como simulada.

## Estado atual

**Kit de prática preparado.** Nenhuma implementação GTM, teste Tag Assistant ou recebimento no GA4 foi comprovado apenas pela existência dos arquivos.

## Referências oficiais

- https://support.google.com/tagmanager/answer/13034206?hl=pt-BR
- https://support.google.com/tagmanager/answer/6107056?hl=pt-BR
- https://support.google.com/analytics/answer/7201382?hl=pt-BR
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.cloud.google.com/data-studio/create-a-report-from-google-sheets
