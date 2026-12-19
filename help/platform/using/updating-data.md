---
product: campaign
title: Atualização dos dados
description: Atualização dos dados
feature: Data Management
audience: platform
content-type: reference
topic-tags: profile-management
exl-id: f7dfbc22-4ac3-4b61-927f-34ecc4e35154
TQID: 'https://experienceleague.adobe.com/Ao7kTRz1lHY0sDhOLoWIZNkHEXnL2wIv-0BU0e-2cOs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '778'
ht-degree: 96%
---
# Atualizar dados{#updating-data}

>[!NOTE]
>
>Esta página se aplica somente a operadores conectados ao Campaign com autenticação nativa.

Os dados vinculados ao perfil de um destinatário podem ser atualizados manualmente ou automaticamente.

## Configurar uma atualização automática {#setting-up-an-automatic-update}

Uma atualização automática pode ser configurada por meio de um fluxo de trabalho. Para mais informações, consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/update-data.html?lang=pt-BR){target="_blank"}.

## Executar uma atualização em massa {#performing-a-mass-update}

Para executar atualizações manuais, clique com o botão direito do mouse nos destinatários selecionados para usar o menu de atalho **[!UICONTROL Actions]** ou use o ícone **[!UICONTROL Actions]**.

![](assets/s_ncs_user_action_icon.png)

Há dois tipos de atualizações: atualização em massa para um conjunto de destinatários e mesclagem de dados entre dois perfis. Para cada ação, um assistente permite configurar a atualização.

### Atualização em massa {#mass-update}

Para atualização em massa, utilize **[!UICONTROL Action > Mass update of selected lines...]**. O assistente ajuda a configurar e executar a atualização.

A primeira etapa do assistente é especificar os campos a serem atualizados.

A seção à esquerda do assistente exibe a lista de campos disponíveis. Utilize o campo **[!UICONTROL Find]** para executar uma pesquisa nesses campos. Pressione a tecla **Enter** para navegar na lista. Os nomes de campos correspondentes à sua entrada aparecem em negrito, conforme mostrado abaixo.

Clique duas vezes nos campos a serem atualizados para exibi-los na seção à direita do assistente.

![](assets/s_ncs_user_update_wizard01_1.png)

Caso ocorra um erro, use o botão **[!UICONTROL Delete]** para excluir um campo da lista de campos que devem ser atualizados.

Selecione ou insira os valores para aplicar aos perfis que serão atualizados.

![](assets/s_ncs_user_update_wizard01_12.png)

Clique em **[!UICONTROL Distribution of values]** para exibir a distribuição de valores do campo selecionado para os destinatários presentes na pasta atual (não apenas os destinatários afetados pela atualização).

![](assets/s_ncs_user_update_wizard01_2.png)

É possível definir filtros para exibir a distribuição de valores nessa janela ou modificar a pasta atual para exibir a distribuição de valores em outra pasta. Estas são ações somente leitura. Elas não afetam a configuração da atualização que está sendo definida.

![](assets/s_ncs_user_update_wizard01_3.png)

Feche essa janela e clique em **[!UICONTROL Next]** para exibir a segunda etapa do assistente de atualização. Nesta etapa, clique em **[!UICONTROL Start]** para iniciar a atualização.

![](assets/s_ncs_user_update_wizard01_4.png)

As informações relativas à execução da atualização são exibidas na seção superior do assistente.

**[!UICONTROL Stop]** permite cancelar a atualização, mas alguns registros podem ter sido atualizados, por isso, parar o processo não cancela essas atualizações. A barra de progresso mostra o quanto a operação avançou.

### Mesclar dados {#merge-data}

Selecione **[!UICONTROL Merge selected lines...]** para iniciar a mesclagem de dois perfis de destinatário. Os perfis a serem mesclados devem ser selecionados antes de escolher esta opção. A mesclagem é configurada e iniciada por meio de um assistente.

O assistente exibe os valores a serem recuperados para cada campo preenchido em um ou outro perfil de origem. Se um ou mais campos nos perfis que serão mesclados tiverem valores diferentes, eles serão exibidos na seção **[!UICONTROL List of conflicts]** É possível então selecionar o perfil padrão usando os botões de opção abaixo da lista, como no exemplo a seguir:

![](assets/s_ncs_user_merge_wizard01_1.png)

Clique em **[!UICONTROL Compute]** para exibir o resultado da sua escolha.

![](assets/s_ncs_user_merge_wizard01_2.png)

Verifique as colunas **[!UICONTROL Result]** das duas seções da janela e clique em **[!UICONTROL Finish]** para executar a mesclagem.

## Exportar dados {#exporting-data}

O conteúdo de uma lista pode ser exportado. Para configurar e executar a exportação:

1. Selecione os registros para exportar.
1. Clique com o botão direito do mouse e selecione **[!UICONTROL Export...]**.

   ![](assets/s_ncs_user_export_list.png)

1. Em seguida, selecione os dados a serem extraídos. Por padrão, todas as colunas exibidas são adicionadas às colunas de saída.

   ![](assets/s_ncs_user_export_list_start.png)

   Para mais informações sobre como configurar o assistente de exportação, consulte [esta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentação do Campaign v8).

## Assinar um serviço {#subscribing-to-a-service}

Na maioria dos casos, os destinatários assinam um boletim informativo por meio de uma página de destino dedicada, conforme explicado [nesta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"}. No entanto, os perfis dos destinatários filtrados podem assinar manualmente um serviço (boletim informativo ou Serviço Viral). Para fazer isso:

1. Selecione os destinatários que deseja assinar e clique com o botão direito do mouse.
1. Selecione **[!UICONTROL Actions > Subscribe selection to a service]**.

   ![](assets/s_ncs_user_selection_subscribe_service.png)

1. Selecione o serviço desejado e clique em **[!UICONTROL Next]**:

   ![](assets/s_ncs_user_selection_subscribe_service_2.png)

   >[!NOTE]
   >
   >Este editor permite criar um novo serviço: clique no botão **[!UICONTROL Create]**.

1. Você pode **[!UICONTROL Send a confirmation message]** para destinatários. O conteúdo desta mensagem pode ser configurado no cenário de assinatura vinculado ao serviço selecionado.
1. Clique no botão **[!UICONTROL Start]** para executar o processo de assinatura.

   ![](assets/s_ncs_user_selection_subscribe_service_3.png)

A seção superior da janela permite monitorar o processo de execução. O botão **[!UICONTROL Stop]** permite interromper o processo. No entanto, os destinatários já processados serão inscritos.

Se você desmarcar a opção **[!UICONTROL Do not keep a trace of this job in the database]**, poderá selecionar (ou criar) a pasta de execução onde as informações desse processo serão armazenadas.

Para verificar o processo, acesse a guia **[!UICONTROL Subscriptions]** nos perfis dos destinatários relacionados a esta operação, ou à guia **[!UICONTROL Subscriptions]** acessada por meio do nó **[!UICONTROL Profiles and Targets > Services and Subscriptions]**.

![](assets/s_ncs_user_selection_subscribe_service_4.png)

>[!NOTE]
>
>Para obter mais informações sobre como criar e configurar serviços de informações, consulte [esta página](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"}.
