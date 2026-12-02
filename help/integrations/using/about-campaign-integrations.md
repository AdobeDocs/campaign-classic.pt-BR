---
product: campaign
title: Sobre integrações do Campaign
description: Use outras soluções da Adobe e combine suas diferentes funcionalidades com o Campaign
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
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
source-git-commit: 503b0c03759c7ca69626252699555a1c7724c324
workflow-type: tm+mt
source-wordcount: '921'
ht-degree: 83%
---
# Introdução às integrações do Adobe Campaign {#about-campaign-integrations}

O [!DNL Adobe CX Enterprise] é um conjunto abrangente das melhores soluções integradas criadas com base em uma plataforma de dados comum com um conjunto comum de soluções e aplicativos avançados.

Saiba mais sobre as integrações funcionais disponíveis entre o Adobe Campaign e as soluções do [!DNL CX Enterprise] [nesta página](https://experienceleague.adobe.com/pt-br/docs/core-services/interface/administration/integrations){_blank}.

A lista completa de soluções da Adobe e serviços de aplicativos que podem ser integrados ao Adobe Campaign, bem como a documentação associada, está disponível [nesta seção](#experience-cloud-integrations).

>[!NOTE]
>
>Como parte da transição do Campaign v7 para o v8, o conjunto de documentações do Campaign Classic foi simplificado e reorganizado. Os recursos comuns agora estão disponíveis apenas no conjunto de documentações do Campaign v8. Para saber mais sobre como conectar o Campaign com as suas soluções, consulte a [documentação do Campaign v8](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/integration){target=_blank}.
>
>[![imagem](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>Essas integrações exigem a implementação do Sistema de gerenciamento de identidades da Adobe (IMS) para fazer logon com uma Adobe ID. [Saiba mais nesta página](../../integrations/using/about-adobe-id.md).
>

## Vincular soluções {#working-with-experience-cloud-solutions}

Várias soluções podem ser vinculadas ao [!DNL CX Enterprise]. Uma **organização** é a entidade-cliente que permite a um administrador configurar grupos e usuários e controlar o logon único (SSO) no [!DNL CX Enterprise]. A organização funciona como uma empresa de logon que abrange todos os produtos e soluções do [!DNL CX Enterprise]. Na maioria das vezes, uma organização é o nome da sua empresa. No entanto, uma empresa pode ter muitas organizações.

A gestão da organização e a vinculação de contas do [!DNL CX Enterprise] são detalhadas no [portal de ajuda da Adobe Experience Cloud](https://experienceleague.adobe.com/pt-br/docs/core-services/interface/administration/organizations){_blank}.

## Gerenciamento de identidade e cookies {#id-and-cookies}

Ao instalar o Adobe Campaign ou integrar uma instalação existente ao [!DNL CX Enterprise], o [Serviço de identidade da Adobe Experience Cloud](https://experienceleague.adobe.com/pt-br/docs/id-service/using/home){_blank} fica habilitado. Esse serviço substitui o cookie permanente usado primeiro e mais importante pelo Adobe Campaign para suas funcionalidades de rastreamento.

O Serviço de identidade da Adobe Experience Cloud (Serviço de ID) fornece um ID universal e persistente que identifica visitantes em todas as soluções no [!DNL CX Enterprise].

Um identificador de visitante único será atribuído aos destinatários que geram logs de rastreamento. Essa ID será salva no campo **[!UICONTROL Requester UUID (@sourceID)]** da tabela **[!UICONTROL nms:trackingLogRcp]**. **Os dados de rastreamento dos destinatários existentes antes do serviço de ID de visitante foram implementados e, portanto, não serão mais utilizáveis**.

O ID será então reconhecido pelas outras soluções do [!DNL CX Enterprise] com o mesmo CNAME. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/id-service/using/reference/analytics-reference/cname){_blank}.

## Integrações do [!DNL CX Enterprise] {#experience-cloud-integrations}

As tabelas a seguir fornecem acesso à documentação de integração do [!DNL CX Enterprise] disponível.

### Integrações comuns a v7 e v8 {#v8-documentation}

Essas integrações são comuns ao Campaign v7 e v8. Eles são documentados somente na documentação do Campaign v8. As informações que se aplicam apenas a implantações locais e híbridas estão disponíveis nas páginas vinculadas na tabela.

<table> 
 <thead> 
  <tr> 
   <th> Soluções e aplicativos<br /> </th> 
   <th> Casos de uso<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> Configure essa integração para criar conteúdos de email ou formulários mapeados para o banco de dados do Adobe Campaign diretamente no <strong>Adobe Experience Manager</strong>.<br /> <p><a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">Saiba mais</a> sobre a integração Adobe Campaign – Adobe Experience Manager. Consulte também <a href="other-v7-specificities.md#aem">especificações locais e híbridas</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> Configure essa integração para inserir imagens que são computadas dinamicamente pelo <strong>Adobe Target</strong> ao abrir o email criado e enviado pelo Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/ac-at" target="_blank">Saiba mais</a> sobre a integração do Adobe Campaign e Adobe Target. Consulte também <a href="other-v7-specificities.md#target">especificações locais e híbridas</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> Configure essa integração para compartilhar públicos-alvo entre as soluções e os aplicativos do CX Enterprise utilizados.<br /> <p><a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">Saiba mais</a> sobre as integrações do Adobe Campaign e Adobe Audience Manager. Consulte também <a href="other-v7-specificities.md#audience-sharing">especificações locais e híbridas</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Ativos</strong><br /> </td> 
   <td> Configure essa integração para inserir ativos da biblioteca do CX Enterprise em emails e páginas de destino criadas no Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">Saiba mais</a> sobre a integração Adobe Campaign - Assets. Consulte também <a href="other-v7-specificities.md#assets">especificações locais e híbridas</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> Configure essa integração para inserir ativos de sua biblioteca do <strong>AEM Assets</strong> em emails e páginas de destino criadas no Adobe Campaign.<br /> <p><a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">Saiba mais</a> sobre a integração Adobe Campaign – AEM Assets. Consulte também <a href="other-v7-specificities.md#assets">especificações locais e híbridas</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Experience Cloud Triggers</strong><br /> </td> 
   <td> Configure a integração dos <strong>Adobe Experience Cloud Triggers</strong>e o Adobe Campaign para enviar emails personalizados a clientes como uma resposta a comportamentos específicos que são detectados no site pelo Adobe Analytics.<br /> <p><a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">Saiba mais</a> sobre a integração do Adobe Campaign e o Experience Cloud Triggers. Consulte também <a href="other-v7-specificities.md#triggers">especificações locais e híbridas</a>.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### Integrações V7 {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> Soluções e aplicativos<br /> </th> 
   <th> Casos de uso<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Plataforma de dados do cliente em tempo real (RTCDP) da Adobe</strong><br /> </td> 
   <td> Configure a integração entre o Adobe Campaign e a Adobe Real-time Customer Data Platform (RTCDP) para compartilhar dados de segmentos e importar públicos-alvo para o Adobe Campaign.<br /> <p><a href="../../integrations/using/get-started-sources-destinations.md">Saiba mais</a> sobre o Campaign – integração da Plataforma de dados do cliente em tempo real da Adobe</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Sistema de gerenciamento de identidades (IMS) da Adobe - Adobe ID</strong><br /> </td> 
   <td> Configure o Adobe IMS para se conectar ao Adobe Campaign com a mesma Adobe ID das outras soluções do CX Enterprise.<br /> É necessário usar uma Adobe ID para fazer logon a fim de utilizar determinadas funcionalidades vinculadas às integrações do CX Enterprise.<br /> <p><a href="../../integrations/using/about-adobe-id.md">Saiba mais</a> sobre a implementação da Adobe ID com o Adobe Campaign.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Analytics Connector</strong><br /> </td> 
   <td> Configure essa integração para permitir que o Adobe Campaign e o Adobe Analytics interajam entre si por meio de segmentos relacionados ao comportamento do usuário após uma campanha de email. Por outro lado, ele envia indicadores e atributos de campanhas de email entregues pelo Adobe Campaign para o Adobe Analytics.<br /> <p><a href="../../integrations/using/gs-aa.md">Saiba mais</a> sobre a integração do Campaign com o Analytics Connectors.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
