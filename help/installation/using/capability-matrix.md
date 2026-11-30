---
product: campaign
title: Matriz de recursos no local, híbridos e hospedados do Campaign
description: Saiba mais sobre as principais diferenças entre implantações hospedadas e no local
feature: Installation, Architecture
exl-id: a2c425a8-9bde-4259-9140-5ada5397ed5f
TQID: 'https://experienceleague.adobe.com/kHWVPyk02eyH47xBzGgik3fq6BSHGKpDXPMrEuVaYM8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e656c701-3899-4db3-989c-de0980ddfffa
    internal-label: Installation
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '337'
ht-degree: 53%
---
# Matriz de recursos por modelo{#capability-matrix-per-model}



O Adobe Campaign Classic vem com um conjunto de módulos e opções. A disponibilidade desses módulos e sua configuração podem depender do tipo de implantação da sua instalação. Este artigo compartilha alguns detalhes sobre as principais diferenças para determinados recursos entre implantações totalmente hospedadas (Managed Services) e no local.

Esta página mostra as principais diferenças entre implantações locais e hospedadas (Managed Services). As especificidades das implantações híbridas dependem dos elementos hospedados pelo Adobe e hospedados em suas instalações.

Os diferentes modelos de hospedagem foram introduzidos [nesta seção](../../installation/using/hosting-models.md).

## Disponibilidade por modelo de implantação {#capability-matrix}

| Recurso | Hospedado | Híbrido | No local | Detalhes |
|-----------------------------------------------|------------------|-----------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Configurar o servidor do Campaign | Por demanda | Disponível | Disponível | [Saiba mais](../../installation/using/the-server-configuration-file.md) |
| CCO de email | Por demanda | Por demanda | Disponível | [Saiba mais](../../installation/using/email-archiving.md) |
| Gerenciar instância de execução do Centro de mensagens | Por demanda | Por demanda | Disponível | [Saiba mais](../../message-center/using/about-transactional-messaging.md) |
| Gerenciamento da plataforma Mid-sourcing | Por demanda | Por demanda | Disponível | [Saiba mais](../../installation/using/mid-sourcing-server.md) |
| Renderização da caixa de entrada via Litmus | Por demanda | Por demanda | Disponível | [Saiba mais](../../delivery/using/inbox-rendering.md) |
| Integração com IMS (Adobe ID) | Por demanda | Por demanda | Por demanda | [Saiba mais](../../integrations/using/about-adobe-id.md) |
| Criptografar/descriptografar dados para transferências de arquivos | Por demanda | Disponível | Disponível | [Saiba mais](../../platform/using/import-and-export-data.md) |
| Compactação/descompactação de arquivos | Por demanda | Disponível | Disponível | [Saiba mais](../../platform/using/import-and-export-data.md) |
| Delegação de nome de domínio | Por demanda | Por demanda | Indisponível | [Saiba mais](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=pt-BR) |
| Instalação do SpamAssassin | Por demanda | Disponível | Disponível | [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/deliverability-management/spamassassin){target="_blank"} (documentação do Campaign v8) |
| Acesso aos relatórios de entrega | Disponível | Por demanda | Disponível | [Saiba mais](../../delivery/using/about-delivery-monitoring.md#deliverability-monitoring) |
| Configuração da autenticação LDAP | Indisponível | Disponível | Disponível | [Saiba mais](../../installation/using/connecting-through-ldap.md) |


## Federated Data Access{#fda}

O Adobe Campaign oferece a opção **Federated Data Access** (FDA) para processar informações armazenadas em um ou mais bancos de dados externos: é possível acessá-los sem alterar a estrutura dos dados do Adobe Campaign. [Saiba mais](../../installation/using/about-fda.md)

>[!CAUTION]
>
>Sistemas de banco de dados externos compatíveis dependem do seu modelo de hospedagem. Saiba mais em [Matriz de compatibilidade do Campaign](../../rn/using/compatibility-matrix.md).
>

**Consulte também**

* [Matriz de compatibilidade](../../rn/using/compatibility-matrix.md)
* [Notas de versão](../../rn/using/latest-release.md)
* [Atualizações do Campaign Classic](../../rn/using/rn-overview.md)
* [Recursos descontinuados e removidos](../../rn/using/deprecated-features.md)
* [Versões [!DNL Gold Standard]](../../rn/using/rn-overview.md)
