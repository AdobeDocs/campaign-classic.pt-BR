---
product: campaign
title: Introdução aos relatórios
description: Saiba mais sobre os relatórios no Campaign Classic v7 e encontre as páginas comuns ao Campaign v7 e v8
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 24%
---
# Introdução aos relatórios {#reporting-overview}

>[!NOTE]
>
>Como parte da transição do Campaign v7 para o v8, o conjunto de documentações do Campaign Classic foi simplificado e reorganizado. Os recursos comuns agora estão disponíveis apenas no conjunto de documentações do Campaign v8. Para saber mais sobre os relatórios, consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}.
>
>[![imagem](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

O Adobe Campaign permite produzir estatísticas sobre os dados do banco de dados com relatórios internos, análise descritiva, relatórios personalizados e cubos. A maioria desses recursos é comum ao Campaign v7 e v8: eles estão documentados na documentação do Campaign v8. Esta página as lista. Ele também apresenta o que é específico do Campaign Classic v7.

## Relatórios no Campaign v7 e v8 {#v8-documentation}

* [Introdução aos relatórios](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}: as ferramentas de relatório e os relatórios internos.
* [Relatórios internos](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}: como acessá-los, e os [relatórios globais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"} e [relatórios de entrega](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}.
* [Práticas recomendadas para relatórios](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}: analise suas necessidades e otimize o design de seus relatórios.
* [Analisar populações](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}: crie relatórios de análise descritiva com o assistente, gerencie-os e casos de uso.
* [Criar novos relatórios](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}: as principais etapas para criar um relatório personalizado e, em seguida, [criar um novo relatório](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}, coletar dados, tabelas, gráficos, layout, conteúdo condicional, recursos avançados, propriedades, acesso e ações.
* [Introdução aos cubos](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}: crie cubos e indicadores e use tabelas dinâmicas para explorar dados.

## Especificações de relatórios no Campaign v7 {#v7-specificities}

### Volumes {#volumes}

* Ao usar o módulo Marketing Analytics, os dados de relatórios não devem exceder 10 milhões de linhas.
* Os relatórios baseados em cubos só podem ser usados como padrão para volumes de dados em 5 milhões de linhas de fatos.

>[!CAUTION]
>
>O **Marketing Analytics** é um módulo do Adobe Campaign. Ele precisa ser instalado na instância para que você possa usar os cubos e as tabelas dinâmicas.

### Taxas de delivery de email {#delivery-rates}

No Campaign v7, a taxa de **Success** de uma entrega de email evolui da seguinte maneira:

* Quando a mensagem é retransmitida para o MTA, a taxa começa em 100% e o log é **Enviado**.
* Quando uma rejeição permanente é relatada, a taxa diminui e o log é **Failed**.
* Quando uma rejeição temporária é relatada, a taxa não é alterada imediatamente e o log é **Enviado**.
* Quando a tentativa de rejeição temporária é bem-sucedida, a taxa não é alterada e o log é **Enviado**.
* Quando a tentativa falhar, a taxa diminui e o log é **Falha**.

No Campaign v8, o cálculo é diferente quando o feedback por email é tratado pelo Serviço de feedback por email (EFS). Saiba mais em [taxas de atualização de dados e entrega de email](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}.

### Atualização de dados {#data-freshness}

No Campaign v7, o delivery é executado na instância de marketing, o que permite um retorno mais rápido do feedback de MTA. No Campaign v8, os logs do delivery são copiados da instância mid-sourcing para a instância de Marketing a cada hora e os contadores são atualizados a cada 10 minutos.
