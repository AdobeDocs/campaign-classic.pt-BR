---
product: campaign
title: Outras especificidades de integração do v7
description: Saiba o que se aplica somente às implantações locais e híbridas do Campaign v7 para as integrações que também estão disponíveis no Campaign v8
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '984'
ht-degree: 33%
---
# Outras especificidades de integração do v7 {#other-v7-specificities}

As seguintes integrações são comuns ao Campaign v7 e v8. Eles estão documentados na [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/integration){target="_blank"}. Esta página descreve o que se aplica somente a implantações locais e híbridas.

## Experience Cloud Triggers {#triggers}

Para obter mais informações sobre como usar este recurso, consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}.

Estas são as especificidades para implantações locais e híbridas:

* Para implementar os Acionadores da Experience Cloud, atualize o tipo de autenticação para o projeto do console do Desenvolvedor no arquivo de configuração **config-&lt;instance-name>.xml**, execute um `config -reload` e reinicie o processo de pipeline:

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* Depois de configurar a opção de pipeline, reinicie o processo de pipeline para que as alterações entrem em vigor:

  ```
  nlserver restart pipelined@instance
  ```

* Se o processo por pipeline falhar com o erro &quot;Nenhuma tarefa corresponde à máscara pipelined@instance&quot;, sua versão do Adobe Campaign não oferecerá suporte ao pipeline. Verifique se o elemento de pipeline está presente no arquivo de configuração. Caso contrário, atualize para o Campaign 20.3 / Gold Standard 11 ou superior.
* Se o processo de pipeline falhar com o erro &quot;o assunto deve ser uma organização ou cliente válido&quot;, verifique se a ID da Organização (ImsOrgId) está definida no arquivo **serverConf.xml**. Verifique também se um ID de organização vazio no arquivo de configuração da instância substitui o padrão. Em caso afirmativo, remova-o.

## Adobe Experience Manager {#aem}

Para obter mais informações sobre como usar este recurso, consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}.

Estas são as especificidades para implantações locais e híbridas:

É altamente recomendável criar uma zona de segurança dedicada ao AEM. Para obter mais informações, consulte o [Guia de instalação](../../installation/using/security-zones.md). Para permitir que o Adobe Experience Manager se conecte ao Adobe Campaign pelo logon e pela senha, abra o arquivo de configuração **serverConf.xml**, acesse o atributo **allowUserPassword** da zona de segurança selecionada e defina-o como **true**.

## Assets {#assets}

Para obter mais informações sobre como usar este recurso, consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}.

Estas são as especificidades para implantações locais e híbridas:

No contexto de um ambiente do Adobe Campaign no local, a integração com o Assets não está disponível, a menos que o AEM Assets também esteja no local.

Os ativos compartilhados da Adobe Experience Cloud podem ser usados em seus emails e páginas de destino da seguinte maneira:

1. Crie um novo email ou uma nova página de destino.

   Se você usar ativos da biblioteca do Adobe Experience Manager Assets, use um modelo de entrega criado ao [configurar a integração](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"} (documentação do Campaign v8).

   Se não tiver esse modelo específico, assegure-se de que nas **Propriedades** da entrega a **[!UICONTROL Content editing mode]** (guia **[!UICONTROL Advanced]**) esteja definida como **DCE** e que a conta externa do AEM usada para acessar a biblioteca de recursos do AEM Assets seja fornecida.

1. Na janela de edição, selecione a opção para adicionar uma imagem:

   * Se estiver usando o [modo de edição padrão](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/emails/defining-the-email-content#adding-images){target="_blank"}, selecione **[!UICONTROL Image]** > **[!UICONTROL Select a shared asset]**.

     ![](assets/dam_insert_image_standard.png)

   * Se estiver usando o [modo de edição avançado](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"} (documentação do Campaign v8) (DCE), vá para um bloco de imagem e, por meio do menu contextual, selecione **[!UICONTROL Select a shared asset]**.

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >Não é possível inserir imagens compartilhadas do Adobe Campaign no [acesso Web](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"} (documentação do Campaign v8) ao usar o DCE.

1. Na janela de seleção que é aberta, selecione uma imagem e depois confirme.

   As imagens disponíveis são da biblioteca da Adobe Experience Cloud ou da biblioteca do AEM Assets, dependendo de como a instância da Adobe Campaign é configurada. Consulte a seção [Configuração do acesso ao Assets](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"} (documentação do Campaign v8).

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>Se você usar a integração com o Adobe Target, poderá usar uma imagem compartilhada como uma imagem padrão. Consulte [esta página](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/ac-at){target="_blank"} (documentação do Campaign v8).

## Adobe Target {#target}

Para obter mais informações sobre como usar este recurso, consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}.

Estas são as especificidades para implantações locais e híbridas:

Como cliente hospedado ou híbrido, entre em contato com o representante da Adobe para configurar a integração com o Adobe Target. As etapas abaixo se aplicam somente a clientes no local.

Essa integração exige:

* [!DNL Adobe CX Enterprise] e organizações da Adobe Target
* Um rawbox do Adobe Target especificado para estabelecer a conexão com o Adobe Campaign

Para configurar essa integração no Adobe Campaign, siga as etapas abaixo:

1. Instale o pacote integrado **[!UICONTROL Integration with the Adobe Experience Cloud]**. [Saiba mais](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   Com este pacote, você tem acesso aos ativos compartilhados por meio do Digital Asset Manager.

1. Habilite a conexão pelo IMS (serviço de conexão da Adobe ID) para usar imagens compartilhadas pela Adobe Experience Cloud em seus emails. [Saiba mais](../../integrations/using/about-adobe-id.md)
1. Navegue até **[!UICONTROL Administration > Platform > Options]** para configurar as opções de servidor e organização (Locatário) do Adobe Target:

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]**: servidor Adobe Target usado para a integração. Essa opção é selecionada por padrão. Esse valor corresponde ao **[!UICONTROL Domain Server]** do Adobe Target, seguido pelo valor **/m2**. Por exemplo: **tt.omtrdc.net/m2**.
   * **[!UICONTROL TNT_TenantName]**: nome da organização da Adobe Target. Esse valor corresponde ao nome do **[!UICONTROL Client]** do Adobe Target.

>[!CAUTION]
>
>Para arquiteturas híbridas e hospedadas, essas opções precisam ser instaladas em todos os servidores, incluindo o [servidor de mid-sourcing](../../installation/using/mid-sourcing-server.md) e a [instância de execução](../../message-center/using/configuring-instances.md#execution-instance).

## Compartilhamento de público-alvo {#audience-sharing}

Para obter mais informações sobre como usar este recurso, consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}.

Estas são as especificidades para implantações locais e híbridas:

Antes de enviar uma solicitação à Adobe para a integração de compartilhamento de público-alvo, verifique se o Adobe Identity Management System (IMS) está ativado em seu sistema. [Saiba mais](../../integrations/using/about-adobe-id.md).
