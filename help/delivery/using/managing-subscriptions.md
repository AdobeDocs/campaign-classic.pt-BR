---
product: campaign
title: Gerenciar assinaturas
description: Saiba como gerenciar assinaturas no Adobe Campaign
badge-v8: label="Also applies to v8" type="Positive" tooltip="Also applies to Campaign v8"
feature: Subscriptions
role: User
exl-id: 16dddd4a-2e1a-4c78-8168-f656657bb9b8
TQID: 'https://experienceleague.adobe.com/BrXFZAa9EiCWFYN6DabgLk9pjw3rS5TXCgzV63e5xmE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: b631758a-142d-425f-b9aa-f756d85cb979
    internal-label: Campaign Email Designer
  - id: c858a28b-ea19-49b0-8d48-828717fad89c
    internal-label: Prepare and test messages
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: e95a583b-fcfa-4524-8666-46a29c828119
    internal-label: Email messaging
  - id: c8da4fdd-eb94-4751-a43c-f82733fb2d6e
    internal-label: Email design
  - id: d5bbe3da-ba85-4242-817e-54f7c4b943e0
    internal-label: A/B testing
  - id: f4da0e76-df77-451e-ad61-21afb7bd8810
    internal-label: Manage deliverability
  - id: d4adbfcb-4ec0-5691-b003-d940294aa34c
    internal-label: Subscriptions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 89%
---
# Gerenciar subscrições{#managing-subscriptions}

## Sobre os serviços de informação {#about-information-services}

Um serviço de informação compreende:

* Registro e subscrições (aceitação),
* Cancelar registro, cancelar subscrições voluntariamente (opt-out) ou cancelamento de subscrições automático (serviço por tempo limitado, por exemplo, como uma oferta de avaliação),
* Mecanismos de confirmação e cancelamento de subscrições (mecanismos simples com confirmação, opt-in duplo etc.),
* Controle de histórico do assinante.

Como um recurso padrão, esses serviços incluem relatórios estatísticos específicos: rastreamento de assinante, nível de fidelidade, tendências de cancelamento de subscrições etc.

Para emails, os links obrigatórios de cancelamento de subscrições são gerados automaticamente e o processo inteiro das opções de aceitação/recusa é totalmente automatizado, com o rastreamento de histórico para garantir total conformidade com as normas em vigor.

Há três modos de serviço de subscrição/unsubscription:

1. manual
1. por importação (somente subscrição),
1. por meio de um formulário da web

>[!NOTE]
>
>Uma amostra para criar um formulário de assinatura com aceitação dupla está detalhada em [esta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/content/web-forms/use-cases-web-forms#create-a-subscription--form-with-double-opt-in){target="_blank"} (documentação do Campaign v8).

## Criação de um serviço de informação {#creating-an-information-service}

É possível criar e gerenciar subscrições de serviços de informações com mensagens de confirmação associadas ou entregas automáticas aos assinantes.

Para acessar o mapa de serviços de informações, abra a guia **[!UICONTROL Profiles and Targets]** e clique no link **[!UICONTROL Services and Subscriptions]**.

![](assets/s_ncs_user_services_new.png)

Para editar um serviço existente, clique em seu respectivo nome. Para criar um serviço, clique no botão **[!UICONTROL Create]** localizado acima da lista.

![](assets/s_ncs_user_services_add.png)

* Insira o nome do serviço no campo **[!UICONTROL Label]** e selecione o canal de entrega: email, dispositivos móveis, Facebook, X (anteriormente conhecido como Twitter) ou aplicativos móveis.

  >[!NOTE]
  >
  >As assinaturas do Facebook e do X estão detalhadas [nesta seção](../../social/using/about-social-marketing.md). As subscrições de aplicativos móveis são detalhadas em [Sobre o canal de aplicativos móveis](about-mobile-app-channel.md).

* Para um serviço de tipo de email, selecione o **Modo de entrega**. Os modos possíveis são: **[!UICONTROL Newsletter]** ou **[!UICONTROL Viral]**.
* Você pode enviar **mensagens de confirmação** para uma subscrição ou unsubscription. Para fazer isso, selecione os modelos que devem ser usados para criar as entregas correspondentes a partir dos campos **[!UICONTROL Subscription]** e **[!UICONTROL Unsubscription]**. Esses modelos devem ser configurados com um target mapping do tipo **[!UICONTROL Subscription]** sem um destino definido. Consulte a seção [Sobre canal de email](about-email-channel.md).
* Por padrão, as subscrições são ilimitadas. É possível desmarcar a opção **[!UICONTROL Unlimited]** para definir uma duração de validade do serviço. A duração pode ser especificada em dias (**[!UICONTROL d]**) ou meses (**[!UICONTROL m]** ).

Depois que o serviço é salvo, ele será adicionado à lista Services and Subscriptions: Clique no nome para editá-lo. Várias guias estão disponíveis. A guia **[!UICONTROL Subscriptions]** permite visualizar a lista de assinantes do serviço de informação (guia **[!UICONTROL Active subscriptions]**) ou o histórico de subscrição/cancelar subscrição (guia **[!UICONTROL History]**). Além disso, é possível adicionar e excluir assinantes a partir desta guia. Consulte [Adição e exclusão de assinantes](#adding-and-deleting-subscribers)

![](assets/s_ncs_user_services_subscriptions.png)

O botão **[!UICONTROL Detail...]** permite examinar as propriedades de subscrição do destinatário selecionado.

Você pode modificar as propriedades de subscrição de um destinatário.

![](assets/s_ncs_user_services_modify.png)

No painel, clique na guia **[!UICONTROL Reports]** para acompanhar as assinaturas: alterações nos níveis de assinatura, número total de assinantes etc. Você pode arquivar relatórios e consultar históricos nessa guia.

## Adição e exclusão de assinantes {#adding-and-deleting-subscribers}

Na guia **[!UICONTROL Subscriptions]** de um serviço de informação, clique em **[!UICONTROL Add]** para adicionar assinantes. Além disso, é possível clicar com o botão direito do mouse na lista de assinantes e selecionar **[!UICONTROL Add]**. Selecione a pasta na qual os perfis das subscrições são armazenados, selecione-os para subscrever-se e clique em **[!UICONTROL OK]** para validar.

Para excluir os assinantes, selecione-os e clique em **[!UICONTROL Delete]**. Além disso, é possível clicar com o botão direito do mouse na lista de assinantes e selecionar **[!UICONTROL Delete]**.

Em ambos os casos, se um modelo de entrega para cancelamentos de subscrição estiver anexado ao serviço, é possível enviar uma mensagem de confirmação para os usuários relacionados (consulte [Criação de um serviço de informações](#creating-an-information-service)). Um aviso permite validar ou não esta entrega:

![](assets/s_ncs_user_services_update.png)

Consulte [Mecanismos de subscrição e cancelamento de subscrição](#subscription-and-unsubscription-mechanisms)

## Entregar aos assinantes de um serviço {#delivering-to-the-subscribers-of-a-service}

Para entregar aos assinantes de um serviço de informação, é possível direcionar os assinantes ao serviço de informação relacionado, como no seguinte exemplo:

![](assets/s_ncs_user_wizard_target_is_a_service01.png)

>[!CAUTION]
>
>O target mapping deve ser **[!UICONTROL Subscriptions]**.

Selecione **[!UICONTROL Subscribers of an information service]** e clique em **[!UICONTROL Next]**.

![](assets/s_ncs_user_wizard_target_is_a_service02.png)

Selecione o serviço de informação específico e clique em **[!UICONTROL Finish]**.

![](assets/s_ncs_user_wizard_target_is_a_service03.png)

A guia **[!UICONTROL Preview]** permite visualizar a lista de assinantes do serviço de informação selecionado.

## Mecanismos de subscrição e unsubscription {#subscription-and-unsubscription-mechanisms}

Você pode configurar mecanismos de subscrição e unsubscription para automatizar o gerenciamento de processos e de assinantes.

>[!NOTE]
>
>É possível enviar uma mensagem de confirmação para os assinantes novos.\
>O conteúdo dessa mensagem é definido na configuração do serviço de informação por meio dos campos **[!UICONTROL Subscription]** ou **[!UICONTROL Unsubscription]**.
>
>As mensagens de confirmação são criadas por meio dos modelos de entrega especificados nesses campos. Esses target mappings devem ser **[!UICONTROL Subscriptions]**.

![](assets/s_ncs_user_subscribe_confirmation.png)

### Subscrever um destinatário a um serviço {#subscribing-a-recipient-to-a-service}

Para registrar destinatários para um serviço de informação, você pode:

* Adicionar manualmente o serviço: para fazer isso, a partir da guia **[!UICONTROL Subscriptions]** do perfil, clique em **[!UICONTROL Add]** e selecione o serviço de informação desejado.

* Subscrever automaticamente um conjunto de assinantes a este serviço. A lista de destinatários pode vir de uma operação de filtragem, grupo, pasta, importação ou seleção direta usando o mouse. Para inscrever esses destinatários, selecione os perfis e clique com o botão direito do mouse. Selecione **[!UICONTROL Actions > Subscribe selection to a service...]**, o serviço desejado e inicie a operação.
* Importar destinatários e inscrevê-los automaticamente em um serviço de informação. Para isso, selecione o serviço em questão na última etapa do assistente de importação.

  Para obter mais informações sobre isso, consulte [esta seção](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentação do Campaign v8).

* Usar um formulário da Web para que os destinatários possam subscrever-se a um serviço.

  Para obter mais informações sobre isso, consulte [esta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/content/web-applications/about-web-applications){target="_blank"} (documentação do Campaign v8).

* Criação de um fluxo de trabalho de segmentação e uso de uma caixa **[!UICONTROL Subscription service]**.

  ![](assets/s_ncs_user_subscribe_from_wf.png)

  Os detalhes sobre fluxos de trabalho e como usá-los estão em [esta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/automation/workflows/introduction/about-workflows){target="_blank"} (documentação do Campaign v8).

### Cancelamento de subscrição de um destinatário em relação a um serviço {#unsubscribing-a-recipient-from-a-service}

#### Cancelamento manual de subscrição {#manual-unsubscribing}

por lei, entregas de email devem conter um link para cancelamento. Os destinatários podem clicar neste link para atualizar seu perfil e ser excluídos do envio das futuras entregas.

O link padrão para cancelamento de assinatura é inserido por meio do último botão da barra de ferramentas do editor de conteúdo fornecido no assistente de entrega (consulte [Sobre a personalização](about-personalization.md)). Quando o destinatário clica nesse link, o perfil é adicionado à lista de bloqueios (recusado), significando que este destinatário não será mais direcionado para qualquer ação de entrega.

Os destinatários podem, no entanto, optar por cancelar a assinatura de um serviço sem cancelar a de todos os serviços. Para permitir isso, é possível usar um formulário web (consulte [esta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/content/web-forms/adding-fields-to-a-web-form#subscription-checkboxes){target="_blank"} (documentação do Campaign v8) ou inserir um link personalizado de cancelamento de subscrição. Consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/personalize/personalization-blocks.html?lang=pt-BR){target="_blank"}.

Também é possível cancelar a assinatura de um destinatário manualmente no perfil do destinatário. Para fazer isso, clique na guia **[!UICONTROL Subscriptions]** do destinatário, selecione o(s) serviço(s) de informações desejado(s) e clique em **[!UICONTROL Delete]**.

Por fim, é possível cancelar a subscrição de um ou mais destinatários por meio do serviço de informação relacionado. Para fazer isso, clique na guia **[!UICONTROL Subscriptions]** do serviço, selecione os destinatários relacionados e clique em **[!UICONTROL Delete]**.

#### Cancelamento automático de subscrição {#automatic-unsubscription}

Um serviço de informação pode ter uma duração limitada. Os destinatários terão a subscrição cancelada automaticamente quando o período de validade expirar. Este período é especificado na guia **[!UICONTROL Edit]** das propriedades do serviço. Ele é expresso em dias.

![](assets/s_ncs_user_services_delay.png)

Você também pode configurar um fluxo de trabalho de cancelamento de subscrições para uma população. Para fazer isso, siga o mesmo procedimento para um fluxo de trabalho de subscrições, mas selecione a opção **[!UICONTROL Unsubscription]**. Consulte [Subscrição de um destinatário a um serviço](#subscribing-a-recipient-to-a-service).

### Rastreamento do assinante {#subscriber-tracking}

É possível rastrear as alterações nas subscrições dos serviços de informações usando o link **[!UICONTROL Reports]** no painel.

![](assets/s_ncs_user_services_report.png)
