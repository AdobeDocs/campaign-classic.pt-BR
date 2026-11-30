---
product: campaign
title: Proteção de privacidade de email no aplicativo de email do Apple
feature: Technote, Privacy, Privacy Tools
description: Saiba como suas campanhas podem ser afetadas pelo recurso Proteção de privacidade de email da Apple
exl-id: e044b35a-b49f-408a-900d-2afe8ff10212
TQID: 'https://experienceleague.adobe.com/i3aMiL43o3Sj7aR1u2KJmlMVe3UiS6j-tLc5augCryk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: ab81f6c3-9317-564f-af92-6670a8784294
    internal-label: Technote
  - id: a7760dfc-5c44-4d77-bb68-c50b1e265c93
    internal-label: Security and privacy
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: ac9c0a9c-8a76-4419-bd64-9c34c5782666
    internal-label: Privacy
  - id: ac72e249-ebbf-4bb6-96c9-596af925419a
    internal-label: Privacy tools
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: c91e1492fa82d528f1f69892a1714787bb592e19
workflow-type: tm+mt
source-wordcount: '2181'
ht-degree: 2%
---
# Proteção de privacidade de email no aplicativo de email do Apple

## O que mudou?

Em 2021, o Apple apresentou novos recursos de proteção de privacidade para seu aplicativo de email nativo. Este aplicativo agora inclui o recurso Proteção de privacidade de email do Apple. Basicamente, os remetentes não podem mais usar o rastreamento de pixels para coletar informações sobre os recipients que optaram por ativar o recurso de Proteção de privacidade de email do Apple.

## Como minhas campanhas são afetadas?

O Adobe Campaign fornece a capacidade de usar pixels de rastreamento para rastrear aberturas de email. Você pode usar esse recurso não apenas para direcionamento e campanhas, mas também para métricas. Por exemplo, você pode usar as taxas de abertura de email para medir a eficácia da campanha e o engajamento do usuário. Resumindo, a segmentação, o direcionamento e as métricas podem ser afetados em suas campanhas.

## Que ações devo realizar?

O novo recurso da Apple é o formato do que está por vir no setor em termos de proteção da privacidade de email. Recomendamos que você siga as recomendações da Adobe.

### Avalie o impacto dos acionadores da campanha

Avalie como essas alterações afetam os acionadores atuais do Campaign. Identifique os workflows nos quais as aberturas de email são usadas como critério para segmentação, direcionamento ou redirecionamento. Leia as [dicas e truques](#find-email-open-tracking).

### Preservar seus dados

Preserve seus dados e consolide seu conhecimento atual sobre dispositivos. Você pode basear os KPIs (indicadores-chave de desempenho) no agente do usuário. Por exemplo, você pode criar KPIs em torno de perfis de pessoas que usam o iOS e o aplicativo de email da Apple. Leia as [dicas e truques](#preserve-tracking-data).

### Arquivar os logs de rastreamento além do período de retenção

Arquive os logs de rastreamento além do período de retenção do Adobe Campaign:

1. Verifique a duração do período de retenção na instância do Campaign.
1. Verifique novamente os target mappings ativos. Determine se você usa tabelas de perfis personalizadas além da tabela de perfis pronta para uso (`nmsRecipient`).
1. Exporte seus logs de rastreamento do Adobe Campaign. Inclua os logs que contêm dados sobre o agente do usuário e o sistema operacional.

### Avaliar a tendência atual em taxas abertas

Determine qual proporção do público-alvo usa o aplicativo de email do Apple em um dispositivo iOS.
Com essa avaliação, você pode identificar possíveis lacunas anômalas e suas causas. Você pode determinar se uma lacuna se deve a problemas de desempenho da campanha ou à funcionalidade de proteção de privacidade da Apple. Leia as [dicas e truques](#measure-ios-footprint).

### Reavalie sua estratégia de campanha e métricas de desempenho

Acima de tudo, recomendamos que você reavalie proativamente sua estratégia de campanha e suas métricas de desempenho de campanha. Você pode se concentrar novamente em métricas mais confiáveis, por exemplo, click-throughs, visualizações de produto e compras.

Recomendamos explorar os dados disponíveis no momento e avaliar a correlação entre as taxas de abertura e outras métricas. Se essas métricas estiverem correlacionadas consistentemente, você poderá melhorar seus acionadores com um bom nível de confiança.

## Dicas e truques

### Medir o espaço geral do iOS {#measure-ios-footprint}

Para coletar insights dos dados do Adobe Campaign, você pode usar relatórios prontos para uso:

* Relatório de **[!UICONTROL Operating Systems]**

  Para identificar a proporção de visitantes por sistema operacional e por versão, use este relatório. [Leia mais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports#operating-systems){target="_blank"} (documentação do Campaign v8).

  Você pode visualizar o detalhamento dos visitantes por sistema operacional em relação ao número total de visitantes.

  ![](../../reporting/using/assets/s_ncs_user_os_report.png)

  Para cada sistema operacional, é possível visualizar o detalhamento dos visitantes por versão do sistema operacional.

  ![](../../reporting/using/assets/s_ncs_user_os_report2.png)

* Relatório de **[!UICONTROL Breakdown of opens]**

  Para identificar a proporção de aberturas de email por sistema operacional, use este relatório. [Leia mais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports#breakdown-of-opens){target="_blank"} (documentação do Campaign v8).

  ![](../../reporting/using/assets/dlv_useragent_report.png)

### Determine como o rastreamento de abertura de email é usado {#find-email-open-tracking}

Você pode identificar os workflows nos quais as aberturas de email são usadas como critério para segmentação, direcionamento e redirecionamento.

Para fazer isso, você pode usar o atributo **[!UICONTROL type]** da URL do link rastreado (**[!UICONTROL url/@type]**). Para aberturas de email, este atributo é definido como **[!UICONTROL Open]**. Este atributo está disponível no editor de consultas, na atividade **[!UICONTROL Query]** em um fluxo de trabalho e em filtros predefinidos. Você pode usar esse atributo como um critério de direcionamento para campanhas de marketing.

![](assets/identify-email-open-tracking-1.png)

Neste exemplo, um profissional de marketing deseja enviar uma oferta de recompensa aos recipients que abriram um email de delivery específico nos últimos sete dias e fizeram uma compra no mês passado. Em queries de workflow, você pode usar aberturas de email de várias maneiras:

* Você pode usar aberturas de email como um critério de direcionamento em uma query.

  Você pode especificar, como uma condição de filtragem, que o tipo de URL dos logs de rastreamento de uma entrega específica deve ser definido como **[!UICONTROL Open]**.

  ![](assets/identify-email-open-tracking-2.png)

* Você pode usar um filtro predefinido. Consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/use-cases/designing-queries/create-a-filter.html?lang=pt-BR){target="_blank"}.

  ![](assets/identify-email-open-tracking-3.png)

  Você pode usar esse filtro predefinido em atividades de query em workflows.

  ![](assets/identify-email-open-tracking-4.png)

  >[!NOTE]
  >
  >Em um fluxo de trabalho, não é possível exibir os critérios de direcionamento de um filtro predefinido.

Para recuperar a lista de fluxos de trabalho em que as aberturas de email são usadas como critério de direcionamento, você deve consultar o esquema `xtk:workflow`. O conteúdo do fluxo de trabalho é armazenado no campo **[!UICONTROL XML memo (data)]** no formato XML.

![](assets/identify-email-open-tracking-5.png)

Você pode especificar que os workflows devem incluir este conteúdo:

`expr="[url/@type] = 2"`

Este critério de direcionamento significa que o tipo de URL rastreada deve ser definido como **[!UICONTROL Open]**.

![](assets/identify-email-open-tracking-6.png)

#### Exemplo de implementação e pacote de amostra

Você pode usar este exemplo de implementação para identificar os workflows nos quais as aberturas de email são usadas como critério de direcionamento e para enviar uma notificação ao operador de campanha de sua escolha. Você pode usar essa implementação para estas finalidades:

* Você pode medir o impacto potencial de alternar de aberturas de email para outro KPI em seus workflows para construção do target. Se você não usar aberturas de email, nenhuma outra ação será necessária.
* Ao reavaliar sua implementação, você pode usar este exemplo para evitar ignorar workflows.

Este exemplo mostra uma implementação personalizada em um único fluxo de trabalho técnico.

![](assets/identify-email-open-wkf-1.png)

>[!IMPORTANT]
>
>O pacote é fornecido apenas como exemplo e não é compatível com o Adobe como um recurso do produto.
>
>Talvez seja necessário adaptar o código de amostra à implementação da campanha.
>
>O usuário final é o único responsável por instalar e usar este pacote de amostra.
>
>É altamente recomendável testar e validar esse pacote em um ambiente de não produção.

Baixe o [pacote de amostra](assets/PKG_Search_workflows_using_Opens_in_queries_V1.xml) e instale-o. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/developer/packages#import-packages){target="_blank"} (documentação do Campaign v8).

Após instalar o pacote, você pode acessar o workflow a partir da pasta que contém os workflows técnicos prontos na sua instância:

`/Administration/Production/Technical workflows/nmsTechnicalWorkflow`

Na interface do usuário, escolha **[!UICONTROL Administration]** > **[!UICONTROL Production]** > **[!UICONTROL Technical workflows]**.

![](assets/identify-email-open-tracking-8.png)

O workflow inclui estas etapas principais:

1. Liste os workflows nos quais as aberturas de email são usadas como critério de direcionamento.
1. Liste os filtros predefinidos nos quais as aberturas de email são usadas como critério de direcionamento.
1. Liste os workflows nos quais esses filtros predefinidos são usados.
1. Mescle as duas listas de workflows em uma lista.
1. Enviar uma notificação por e-mail para o operador especificado.

O workflow inclui estas etapas detalhadas:

1. A atividade inicial é uma atividade de consulta no esquema `xtk:workflow`. Essa atividade é usada para encontrar, na instância de acordo, as consultas explícitas do fluxo de trabalho que incluem aberturas de email como um critério de direcionamento.

   ![](assets/identify-email-open-tracking-9.png)

   ![](assets/identify-email-open-tracking-10.png)

   ![](assets/identify-email-open-tracking-11.png)

   Uma lista de workflows é retornada como resultado.

   ![](assets/identify-email-open-tracking-12.png)

   Como essas informações são reutilizadas, o nome da tabela de trabalho é armazenado em uma variável de instância de workflow global.

   ![](assets/identify-email-open-tracking-13.png)

1. Uma segunda query é usada para encontrar os filtros predefinidos que incluem aberturas de email.

   ![](assets/identify-email-open-tracking-14.png)

   ![](assets/identify-email-open-tracking-15.png)

   ![](assets/identify-email-open-tracking-16.png)

   Uma lista de filtros predefinidos é retornada como resultado.

   ![](assets/identify-email-open-tracking-17.png)

1. Essa lista de filtros predefinidos é usada para localizar os workflows nos quais esses filtros são usados.
1. Ambas as listas de workflows são mescladas em uma lista.

   Para essa finalidade, é usado o código JavaScript.

   ![](assets/identify-email-open-tracking-18.png)

   ```javascript
   const queryPredFilter = xtk.queryDef.create(
     <queryDef schema={vars.targetSchema} operation="select">
        <select>
          <node alias="@id" expr="@id" />
          <node alias="@name" expr="@name"  />
        </select>
        <where/>
     </queryDef>
       ).ExecuteQuery()
   
   var qDef =
     <queryDef schema="xtk:workflow" operation="select">
       <select>
         <node expr="@id"/>
         <node expr="@internalName"/>
         <node expr="@label"/>
       </select>
       <where>
         <condition boolOperator="OR" expr={"data like '%expr=[url/@type] = 2%'" }/>
       </where>
     </queryDef>
   
   for each (var filter in queryPredFilter) {       
   
      //logInfo (filter.@name);
      var condition;
      condition =<condition boolOperator="OR" expr={"data like '%" + filter.@name + "%'" }/>
      qDef.where.appendChild(condition);   
   
   }
   
   var queryWorkflowList = xtk.queryDef.create(qDef);
   var workflowList = queryWorkflowList.ExecuteQuery();
   
   var sWorkflowList = "";
   var iCount = 0
   for each (var workflow in workflowList) {       
   
      //logInfo ("Workflow ID: " + workflow.@id + " in " + instance.vars.mainTargetSchema);
   
      iWorkflowId = workflow.@id;
      iWorkflowName = workflow.@internaName;
      iWorkflowLabel = workflow.@label;
   
       xtk.session.Write(
             <{instance.vars.mainTargetSchema.split(':')[1]}
               _operation="insertOrUpdate"       
               _key="@id"
               xtkschema={instance.vars.mainTargetSchema}
               id={iWorkflowId}
               internaName={iWorkflowName}
               label={iWorkflowLabel}
             />
       )
   }
   ```

1. Os workflows duplicados são removidos da lista mesclada.

   ![](assets/identify-email-open-tracking-19.png)

1. Um teste é executado para verificar se a lista não está vazia.

   ![](assets/identify-email-open-tracking-20.png)

   Se a lista não estiver vazia, ela será inserida em uma tabela do HTML para notificações por email.

   ![](assets/identify-email-open-tracking-21.png)

   ```js
   const queryWorkflow = xtk.queryDef.create(
       <queryDef schema={vars.targetSchema} operation="select">
           <select>
               <node alias="@id" expr="@id" />
               <node alias="@internalName" expr="@internalName"  />
               <node alias="@label" expr="@label"  />
           </select>
           <where/>
       </queryDef>
   ).ExecuteQuery()
   
   var sWorkflowList = '<table border="0" >';
   
   sWorkflowList = sWorkflowList + "<tr><th>Worklow Id</th><th>Name</th><th>Label</th></tr>";
   
   for each (var workflow in queryWorkflow) {       
   
      sWorkflowList = sWorkflowList + "<tr>" +
                       "<td>" + workflow.@id + "</td>" +
                       "<td>" + workflow.@internalName + "</td>" +
                       "<td>" + workflow.@label + "</td>" +
                       "</tr>";
   
   }
   
   sWorkflowList = sWorkflowList + "</table>";
   
   instance.vars.workflowList = sWorkflowList;
   ```

1. A tabela HTML é adicionada ao template de notificação.

   ```js
   <%= instance.vars.workflowLIst%>
   ```

   ![](assets/identify-email-open-tracking-22.png)

   As notificações por email contêm a lista de workflows que incluem aberturas de email como critério de direcionamento em consultas.

   ![](assets/identify-email-open-tracking-23.png)

### Preservar os dados de rastreamento atuais {#preserve-tracking-data}

#### Quais dados são afetados?

Os dados do perfil são enriquecidos com dados de rastreamento de ações como aberturas de email e click-throughs. O rastreamento também fornece, por meio do agente do usuário, quando essas informações estão disponíveis, informações importantes sobre os dispositivos do usuário.

Resumindo, os dados de rastreamento do Adobe Campaign fornecem essas informações:

* O perfil associado à pessoa que abriu ou clicou em uma mensagem de email específica
* A data de abertura
* O dispositivo usado, por exemplo, iPhone ou Mac
* O sistema operacional e a versão, por exemplo, iOS 15, macOS 12 ou Windows 10
* O aplicativo, como um aplicativo de email ou um navegador da web, e a versão, por exemplo, Outlook 2019

#### Por que devo preservar os dados de rastreamento?

Recomendamos que você preserve esses dados por vários motivos:

* Esses dados são retidos pela Adobe Campaign por um período limitado. O período de retenção varia, dependendo da configuração da sua instância.

  Verifique a configuração da sua instância. [Leia mais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/privacy/security#consent){target="_blank"}.

* Além das alterações recentes do Apple, você pode usar os dados de rastreamento para adicionar imenso valor e impulsionar o engajamento do seu público-alvo.
* O Apple pode trazer mais alterações ao aplicativo de email nativo e ao recurso de Proteção de privacidade de email.

Por todos esses motivos, recomendamos que você exporte esses dados o mais rápido possível. Caso contrário, os dados de rastreamento de parte do público-alvo poderão ser afetados negativamente.

#### Como posso preservar os dados de rastreamento?

Para preservar os dados de rastreamento, é necessário exportá-los do Adobe Campaign para o sistema de informações. [Leia mais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentação do Campaign v8).

>[!IMPORTANT]
>
>O exemplo a seguir foca no esquema `nms:Recipient` pronto para uso, que é o esquema de perfil padrão. Se você usar mapeamentos de destino personalizados adicionais que são anexados a perfis personalizados, recomendamos estender essa estratégia de exportação para todas as tabelas de logs personalizadas. [Leia mais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/developer/schemas-forms/target-mapping){target="_blank"} (documentação do Campaign v8).

##### Princípio

Por padrão, o esquema `nms:Recipient` está vinculado a três esquemas que você deve exportar:

| Esquema | Conteúdo |
| --- | --- |
| nms:trackingLogRcp | Dados de rastreamento, para com, o usuário, a hora e a mensagem relacionada |
| nms:trackingUrl | Detalhes sobre o link, incluindo a natureza, por exemplo, uma abertura de email ou um click-through |
| nms:userAgent | Informações sobre o dispositivo |

As tabelas são vinculadas no modelo de dados.

![](assets/data-schema-for-tracking-data.png)

Use essas relações para criar uma única consulta de exportação.

![](assets/export-tracking-data-1.png)

Você pode enriquecer esses dados com informações úteis de schemas vinculados:

| Esquema | Conteúdo |
| --- | --- |
| nms:Recipient | Detalhes relacionados a perfis |
| nms:Delivery | Informações sobre a mensagem à qual o usuário reagiu |

É possível exportar o resultado para uma solução de armazenamento externo compatível com o Adobe Campaign:

* SFTP
* S3
* Blob do Azure

##### Implementação

Este exemplo mostra como exportar dados de rastreamento do Adobe Campaign.

1. Crie um fluxo de trabalho que comece com um query.

   A query inicial é usada para recuperar os logs de rastreamento dos últimos três meses.
   Você pode usar um query incremental para extrair apenas os registros que ainda não foram exportados.

   Adicione todas as informações necessárias do nó **[!UICONTROL Additional data]**.

   ![](assets/export-tracking-data-2.png)

1. Adicione uma atividade **[!UICONTROL Data extraction (file)]**. Mapeie todos os dados do query para um formato de arquivo de extração.

   ![](assets/export-tracking-data-3.png)

   Escolha o formato de arquivo, por exemplo, TXT ou CSV.

   ![](assets/export-tracking-data-4.png)

1. Adicione a terceira e última atividade para fazer upload do arquivo em uma solução de armazenamento compatível.

![](assets/export-tracking-data-5.png)

##### Implementação avançada: detalhamento por dispositivo iOS

Você pode usar fluxos de trabalho para determinar se um destinatário usa o aplicativo de email do Apple. Você pode dividir logs de rastreamento por dispositivo. Por exemplo, você pode usar filtros de consulta para dividir registros por dispositivo iOS:

| Aplicativo | Sistema operacional ou dispositivo  | Filtro de consulta |
| --- | --- | --- |
| E-mail do Apple | iOS 15 | `operating System (Browser) contains 'iOS 15' and browser (Browser) contains 'ApplewebKit'` |
| E-mail do Apple | iOS 14 ou iOS 13 | `browser contains 'AppleWebKit' and operating System of browser contains 'iOS 14' or operating System of browser contains 'iOS 13'` |
| E-mail do Apple | Dispositivos móveis iOS: iPad, iPod e iPhone | `device (Browser) contains iPhone or device (Browser) equal to iPod or device (Browser) equal to iPad and browser (Browser) equal to 'AppleWebKit'` |
| E-mail do Apple | iPhone, iPad ou iPod | `browser (Browser) equal to 'AppleWebKit' and device (Browser) equal to iPhone or device (Browser) equal to iPod or device (Browser) equal to iPad` |
| E-mail do Apple | Mac | `browser (Browser) equal to 'AppleWebKit' and operating System (Browser) contains 'Mac'` |
| Safari | macOS | `browser (Browser) equal to 'Safari' and device (Browser) equal to PC and operating System (Browser) contains 'Mac'` |
| Safari | Dispositivos móveis | `browser (Browser) equal to 'Safari' and device (Browser) equal to iPad or device (Browser) equal to iPod or device (Browser) equal to iPhone` |

![](assets/export-tracking-data-6.png)

É possível usar essas regras para vários propósitos:

* Exportar e arquivar dados em uma solução de armazenamento externo
* Calcular os KPIs a serem anexados a perfis
* Criar listas de supressão
* Relatórios

Estes exemplos mostram como é possível usar workflows para dividir registros por dispositivo iOS:

* O primeiro exemplo de fluxo de trabalho inclui estas atividades:

  1. A atividade inicial **[!UICONTROL Query]** é usada para selecionar todas as aberturas de email dos últimos três meses.
  1. Uma atividade **[!UICONTROL Split]** é usada para dividir a seleção por aplicativo de email, navegador, sistema operacional e dispositivo.

  1. Uma atividade **[!UICONTROL Deduplication]** segue cada atividade **[!UICONTROL Split]**. A atividade **[!UICONTROL Deduplication]** é usada para remover endereços de email duplicados.

     A atividade **[!UICONTROL Deduplication]** é posicionada após a atividade **[!UICONTROL Split]** para evitar a perda de informações sobre destinatários que usam vários dispositivos.

  1. Uma atividade **[!UICONTROL End]** segue cada atividade **[!UICONTROL Deduplication]**.

  Esse tipo de workflow é útil se você armazenar recipients somente na tabela de recipients predefinida para direcionamento.

  ![](assets/export-tracking-data-wkf-1.png)

* O segundo exemplo de fluxo de trabalho inclui estas atividades:

  1. A atividade inicial **[!UICONTROL Query]** é usada para selecionar todas as aberturas de email dos últimos três meses.
  1. Uma atividade **[!UICONTROL Deduplication]** é usada para remover endereços de email duplicados.
  1. Uma atividade **[!UICONTROL Fork]** é usada:

     * Em uma transição, a atividade **[!UICONTROL Change dimension]** é usada para encontrar os recipients aos quais o log de rastreamento se refere.
     * Na outra transição, a atividade **[!UICONTROL Split]** é usada para dividir a seleção por aplicativo de email, navegador, sistema operacional e dispositivo.

  1. Uma atividade **[!UICONTROL End]** segue cada transição após a atividade **[!UICONTROL Split]**.

  Esse tipo de workflow é útil se você armazenar recipients em uma tabela diferente da tabela de recipients predefinida.

  ![](assets/export-tracking-data-wkf-2.png)
