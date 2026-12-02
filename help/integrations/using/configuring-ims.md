---
product: campaign
title: Configuração de IMS
description: Saiba como se conectar via Adobe ID
feature: Configuration
badge-v7-prem: label="On-premise/hybrid only" type="Caution" url="https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/architecture-and-hosting-models/hosting-models-lp/hosting-models.html?lang=pt-BR" tooltip="Applies to on-premise and hybrid deployments only"
audience: integrations
content-type: reference
topic-tags: connecting-via-an-adobe-id
exl-id: b70ca220-1c81-4b23-b07a-a2cd694877fe
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
source-git-commit: 1b8805ac952da110858c88fc2c252aece69ad2bf
workflow-type: ht
source-wordcount: '360'
ht-degree: 100%
---
# Configuração de IMS{#configuring-ims}

>[!IMPORTANT]
>
>Como usuário de serviços hospedados ou gerenciados do Campaign, sua implementação do Adobe IMS é de propriedade da Adobe. As etapas descritas abaixo se aplicam apenas a clientes locais e híbridos.
> A implementação do Adobe IMS só deve ser executada por administradores técnicos da Adobe. Entre em contato com seu representante da Adobe para iniciar o processo de implementação.

## Pré-requisitos {#prerequisites}

* Você deve ter um nome e ID da organização do [!DNL Adobe CX Enterprise]. Para encontrar a ID da sua organização, consulte [esta página](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=pt-BR){_blank}.
* Você precisa adicionar usuários no [!DNL CX Enterprise]. Para obter mais informações, consulte [esta página](https://experienceleague.adobe.com/docs/core-services/interface/administration/admin-getting-started.html?lang=pt-BR){_blank}.

>[!NOTE]
>
>Certifique-se de que os usuários estão vinculados aos grupos do [!DNL CX Enterprise] que serão sincronizados com o Adobe Campaign. [Saiba mais](#configuring-the-external-account).

## Atualização do console {#updating-the-console}

Para usar esta funcionalidade, é imprescindível instalar a versão mais recente do console do cliente.

## Instalação do pacote {#installing-the-package}

Você deve instalar o pacote **[!UICONTROL Integration with the Adobe Experience Cloud]** integrado. A instalação de um pacote de integração é a mesma de um pacote padrão, que é detalhada [nesta página](../../installation/using/installing-campaign-standard-packages.md).

![](assets/ims_6.png)

## Configuração da conta externa {#configuring-the-external-account}

Configure a conta externa da **Adobe Experience Cloud** no **[!UICONTROL Administration > Platform > External accounts]**.

![](assets/ims_5.png)

Insira a seguinte informação:

* Informações de conexão do servidor IMS usado (ID e segredo). Essas informações são fornecidas pela equipe de atendimento ao cliente da Adobe. Para obter mais informações, consulte as [Perguntas frequentes dos administradores da Adobe Experience Cloud](https://experienceleague.adobe.com/docs/core-services/interface/manage-users-and-products/faq.html?lang=pt-BR).

  O endereço do **[!UICONTROL Callback server]** deve ser especificado em **https**. Esse campo corresponde ao URL de acesso da sua instância do Adobe Campaign.

* ID da organização: para encontrar a ID da sua organização, consulte [esta página](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=pt-BR){_blank}.

* Máscara de associação: esse campo permite definir a sintaxe que permitirá que os nomes de configuração no Painel Enterprise sejam sincronizados com os grupos no Adobe Campaign. Se você usar a sintaxe “Campaign - tenant_id - (.&#42;)”, o grupo de segurança criado no Adobe Campaign será vinculado ao nome de configuração “Campaign - tenant_id - internal_name” no painel da empresa.

* Informações de conexão da Adobe Experience Cloud, que é o nome do locatário da Adobe Experience Cloud.
