---
product: campaign
title: Importar e exportar dados
description: Encontre as páginas do Campaign v8 que descrevem importações e exportações e as informações específicas de implantações locais e híbridas
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 12%
---

# Importar e exportar dados {#import-and-export-data}

O Campaign permite carregar dados de arquivos no banco de dados e extrair dados dele. Você pode executar processos únicos com os assistentes de importação e exportação ou automatizá-los em workflows.

>[!NOTE]
>
>Como parte da transição do Campaign v7 para o v8, o conjunto de documentações do Campaign Classic foi simplificado e reorganizado. Os recursos comuns agora estão disponíveis apenas no conjunto de documentações do Campaign v8. Esta página lista essas páginas e descreve as informações específicas para implantações locais e híbridas.
>
>[![imagem](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## Importação e exportação na documentação do Campaign v8 {#v8-documentation}

* [Importar e exportar dados](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"} (documentação do Campaign v8): visão geral de todas as páginas de importação e exportação.
* [Usar os assistentes de importação e exportação](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} (documentação do Campaign v8): configure uma importação ou exportação passo a passo, mapeie os campos, reconcilie os dados e manipule erros.
* [Importar exemplos](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"} (documentação do Campaign v8): exemplos genéricos para importar uma lista de destinatários, adicionar novos registros, atualizar, inserir e enriquecer dados.
* [Monitorar execução de trabalhos](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"} (documentação do Campaign v8): rastreie trabalhos de importação e exportação, leia seus logs e rejeições e entenda seus status.
* [Compactar e criptografar arquivos](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (documentação do Campaign v8): compacte e criptografe os arquivos exportados, descompacte e descriptografe os arquivos importados.
* [Práticas recomendadas do servidor SFTP](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (documentação do Campaign v8): usar o servidor SFTP com segurança e solucionar problemas de conexão.
* [Práticas recomendadas de importação e exportação](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"} (documentação do Campaign v8): mantenha seus dados consistentes e evite erros comuns.

## Específico para implantações locais e híbridas {#on-premise-hybrid}

### Instalar os utilitários de compactação e criptografia {#install-utilities}

Se a instalação do Adobe Campaign estiver no local, instale o utilitário que deseja usar (por exemplo, GPG ou GZIP) e as chaves necessárias (chave de criptografia) no servidor de aplicativos. Siga as etapas descritas em [Compactar e criptografar arquivos](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"} (documentação do Campaign v8).

### Configurar os comandos de pré-processamento {#preprocessing-commands}

Se estiver trabalhando com uma implantação híbrida, você poderá configurar os comandos de pré-processamento usados para descompactar ou descriptografar arquivos diretamente do arquivo de configuração do servidor (serverConf.xml). [Saiba como configurar comandos de pré-processamento no arquivo de configuração do servidor](../../installation/using/the-server-configuration-file.md#preprocesscommand).

### Requisitos do Painel de controle do Campaign {#control-panel}

Para gerenciar chaves GPG ou monitorar o armazenamento do servidor SFTP com o Painel de Controle do Campaign, sua instância deve ser atualizada com a [compilação mais recente disponível](../../rn/using/rn-overview.md). Saiba como verificar a versão [nesta seção](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version).

Para descriptografar arquivos com uma chave gerada no Painel de controle do Campaign, sua instância também deve estar hospedada no AWS. Para verificar se sua instância está hospedada no AWS, siga as etapas detalhadas [nesta página](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=pt-BR){target="_blank"}.

### Solução de problemas do erro &quot;Não foi possível resolver o nome do host&quot; {#resolve-host-name}

Quando uma transferência de arquivo falha com o erro &quot;Não foi possível resolver o nome do host&quot;, os logs de sessão e as verificações de incluo na lista de permissões são descritos nas [Práticas recomendadas do servidor SFTP](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"} (documentação do Campaign v8). Além disso, se você puder acessar o servidor do Adobe Campaign, verifique o seguinte:

1. Verifique se o nome do servidor foi adicionado ao servidor DNS local.
1. Em caso afirmativo, execute o seguinte comando no servidor do Adobe Campaign para obter o endereço IP:

   `nslookup <server domain name>`

   Isso confirma que o servidor FTP funciona e está acessível no servidor de aplicativos do Adobe Campaign.

1. Execute os comandos tracert e telnet no servidor do Adobe Campaign e no servidor SFTP para ver se há problemas de conexão.
