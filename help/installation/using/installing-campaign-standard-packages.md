---
product: campaign
title: Instalar pacotes integrados do Campaign Classic
description: Saiba como instalar pacotes integrados do Campaign
feature: Installation, Application Settings
badge-v7-prem: label="On-premise/hybrid only" type="Caution" url="https://experienceleague.adobe.com/docs/campaign-classic/using/installing-campaign-classic/architecture-and-hosting-models/hosting-models-lp/hosting-models.html?lang=pt-BR" tooltip="Applies to on-premise and hybrid deployments only"
exl-id: 2bc077c4-ed65-4157-bfc9-df5d0442f476
TQID: 'https://experienceleague.adobe.com/o-8uf081NQCy3ZB8mmLk0Gm8J9Pu--Zh4znqn3HUjr0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e656c701-3899-4db3-989c-de0980ddfffa
    internal-label: Installation
  - id: ca3c1dd6-bdd2-41a9-bc5a-e35f5cca9e63
    internal-label: Application settings
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '1493'
ht-degree: 17%
---
# Instalar pacotes integrados do Campaign Classic{#installing-campaign-standard-packages}



## Sobre pacotes integrados {#campaign-standard-packages}

Os pacotes integrados contêm um conjunto de recursos que podem ser instalados de acordo com as suas necessidades e dependendo do seu contrato. A lista completa de pacotes integrados do Campaign está disponível abaixo.

>[!CAUTION]
>
>Você só pode instalar pacotes que correspondam às opções mencionadas em seu contrato de licença.
>
>A instalação de um novo pacote pode afetar toda a sua plataforma: ele deve ser testado e validado antes da implantação final.
>
>Depois que um pacote é instalado, você não pode desinstalá-lo.
>
>Como cliente hospedado ou híbrido, entre em contato com a Adobe para implantar um novo pacote integrado.

Para instalar um pacote incorporado:

1. Acesse o assistente de importação de pacotes do **[!UICONTROL Tools > Advanced > Import package]** no console do cliente do Adobe Campaign.
1. Selecione **[!UICONTROL Install a standard package]**.
1. Na lista de pacotes, marque os pacotes que deseja instalar.
   >[!NOTE]
   >
   >Quando um pacote está esmaecido, significa que o já está instalado ou não é compatível com sua instância. A compatibilidade está detalhada na tabela abaixo.
1. Clique em **[!UICONTROL Next]** e, em seguida, em **[!UICONTROL Start]** para começar a instalação do pacote.

   Depois que os pacotes forem instalados, a barra de progresso mostrará **100%** e você poderá ver a seguinte mensagem nos registros de instalação: **[!UICONTROL Installation of packages successful]**.

1. **[!UICONTROL Close]** a janela de instalação.

Os pacotes agora estão instalados.

### Lista de pacotes prontos para uso {#list-of-standard-packages}

A tabela a seguir lista todos os pacotes integrados do Campaign.

<table> 
 <thead> 
  <tr> 
   <th> Pacote </th> 
   <th> Descrição </th> 
   <th> Tipo de instância </th>
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> Entrega<br /> </td> 
   <td> Monitora deliveries e eventuais problemas encontrados quando as mensagens são enviadas. <a href="../../delivery/using/about-delivery-monitoring.md">Saiba mais</a><br /> </td> 
   <td> Todos</td> 
  </tr> 
  <tr> 
   <td> Campanhas de marketing (Campanha)<br /> </td> 
   <td> Define, otimiza, executa e analisa campanhas de comunicação e marketing. <a href="https://experienceleague.adobe.com/docs/campaign/campaign-v8/campaigns/campaigns.html?lang=pt-BR" target="_blank">Saiba Mais</a><br /> </td> 
   <td> Marketing</td>
  </tr> 
  <tr> 
   <td> Gestão dos Recursos de Marketing (MRM)<br /> </td> 
   <td> Controla ações de marketing em um modo colaborativo fornecendo gerenciamento e rastreamento das tarefas, orçamentos e recursos de marketing. <a href="https://experienceleague.adobe.com/docs/campaign/automation/mrm/about-marketing-resource-management.html?lang=pt-BR" target="_blank">Saiba Mais</a> <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Mecanismo de oferta (interação)<br /> </td> 
   <td> Responde em tempo real durante uma interação com um determinado contato (um cliente ou target) fazendo uma ou várias ofertas adaptadas.  Opcional. <a href="../../interaction/using/interaction-and-offer-management.md#packages-configuration">Saiba Mais</a> <br /> </td> 
   <td> Todos<br /> </td> 
  </tr> 
  <tr> 
   <td> Controle do mecanismo de oferta com instância de execução. Opcional.<br /> </td> 
   <td> Pacote a ser instalado na instância de controle do mecanismo de oferta (interação). <a href="../../interaction/using/distributed-architectures.md#packages-configuration">Saiba Mais</a> </td> 
   <td> Marketing<br /> </td>  
  </tr> 
  <tr> 
   <td> Mecanismo de oferta para instâncias de execução. Opcional.<br /> </td> 
   <td> Pacote a ser instalado nas instâncias de execução do Mecanismo de oferta (interação). <a href="../../interaction/using/distributed-architectures.md">Saiba Mais</a> </td> 
   <td> Mid, Execução <br /> </td>  
  </tr> 
  <!--
  tr> 
   <td> Lead Management (Leads) (deprecated)<br /> </td> 
   <td> Simplifies the process of building and maintaining the entire leads management life cycle. <br /> </td> 
   <td> Yes<br /> </td> 
   <td> Optional, <a href="https://helpx.adobe.com/campaign/kb/deprecated-and-removed-features.html">Learn More</a> </td> 
  </tr
  --> 
  <tr> 
   <td> Redes sociais (Marketing social) <br /> </td> 
   <td> Sincroniza o Adobe Campaign com X (anteriormente conhecido como Twitter) e Facebook. <a href="../../social/using/about-social-marketing.md">Saiba Mais</a> <br /> </td> 
   <td> Todos</td> 
  </tr> 
  <tr> 
   <td> Controle de mensagens transacionais (Centro de Mensagens - Controle)<br /> </td> 
   <td> Gerencia mensagens de acionamento geradas por eventos acionados de sistemas de informações. Opcional. <a href="../../message-center/using/about-transactional-messaging.md">Saiba Mais</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Execução de mensagem transacional (Centro de Mensagens - Execução) <br /> </td> 
   <td> Garante maior disponibilidade e melhor gerenciamento de carga. Opcional. <a href="../../message-center/using/about-transactional-messaging.md">Saiba Mais</a><br /> </td> 
   <td> Execução<br /> </td>
  </tr> 
  <tr> 
   <td> Canal LINE<br /> </td> 
   <td> Envia deliveries usando o canal LINE com o Adobe Campaign. Opcional. Mensagens transacionais (pacote do centro de mensagens) obrigatório. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/other-channels/line" target="_blank">Saiba mais</a> (documentação do Campaign v8) <br /> </td> 
   <td> Todos<br /> </td> 
  </tr> 
  <tr> 
   <td> Canal de correspondência direta<br /> </td> 
   <td> Envia deliveries usando o canal de correspondência direta com o Adobe Campaign. Opcional. <a href="../../delivery/using/about-direct-mail-channel.md">Saiba Mais</a><br /> </td> 
   <td> Todos<br /> </td>
  </tr> 
  <tr> 
   <td> Canal móvel (SMS) <br /> </td> 
   <td> Envia deliveries usando o canal Mobile/SMS com o Adobe Campaign. Opcional. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/sms/sms" target="_blank">Saiba mais</a> (documentação do Campaign v8) <br /> </td> 
   <td> Todos<br /> </td> 
  </tr> 
   <tr> 
   <td> Canal telefônico<br /> </td> 
   <td> Envia deliveries usando o canal de telefone com o Adobe Campaign. Usado para a central de atendimento. Opcional. <a href="../../delivery/using/communication-channels.md">Saiba Mais</a> <br /> </td> 
   <td> Todos<br /> </td> 
  </tr> 
  <tr> 
   <td> Canal de aplicativo móvel<br /> </td> 
   <td> Usa a plataforma Adobe Campaign para enviar notificações personalizadas para terminais iOS e Android por meio de aplicativos. Opcional. <a href="../../delivery/using/about-mobile-app-channel.md">Saiba Mais</a> <br /> </td> 
   <td> Todos<br /> </td> 
  </tr> 
  <tr> 
   <td> Gerenciador de Conteúdo<br /> </td> 
   <td> Cria informativos ou sites recorrentes e, em seguida, valida e publica suas mensagens. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/content-management/about-content-management" target="_blank">Saiba Mais</a> <br /> </td> 
   <td> </td>
  </tr> 
  <tr> 
   <td> Pesquisas online (Gerenciador de Pesquisas)<br /> </td> 
   <td> Cria e gerencia formulários online para adicionar ou modificar informações de perfil, para assinar, para cancelar a inscrição ou um formulário de entrada em competição. Opcional. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/content/surveys/about-surveys" target="_blank">Saiba mais</a> (documentação do Campaign v8) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Análise de marketing<br /> </td> 
   <td> Permite analisar e medir dados, calcular estatísticas, simplificar e otimizar a criação e o cálculo do relatório. Além disso, é possível criar relatórios e populações do target. Opcional. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes" target="_blank">Saiba Mais</a><br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Gestor de Resposta<br /> </td> 
   <td> Mede o sucesso e a lucratividade de campanhas de marketing ou apresentações de oferta para todos os canais de comunicação.  Opcional. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/automation/response-manager/about-response-manager" target="_blank">Saiba mais</a> (documentação do Campaign v8) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Acesso a dados externos (Federated Data Access)<br /> </td> 
   <td> Fornece a opção Federated Data Access (FDA) para processar informações armazenadas em um ou mais bancos de dados externos, de modo que você possa acessá-los sem alterar a estrutura dos dados do Adobe Campaign.  Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/workflows/advanced-management/accessing-an-external-database-fda.html?lang=pt-BR" target="_blank">Saiba Mais</a> <br /> </td> 
   <td> Todos<br /> </td> 
  </tr> 
  <tr> 
   <td> Otimização de campanha<br /> </td> 
   <td> Controla, filtra e monitora o envio de deliveries para que as mensagens enviadas atendam melhor às necessidades e expectativas dos clientes, de acordo com as políticas de comunicação da empresa. Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/campaign-optimization/campaign-typologies.html?lang=pt-BR" target="_blank">Saiba Mais</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Monitoramento da entregabilidade (Entregabilidade por email)<br /> </td> 
   <td> Mede o sucesso das campanhas em chegar à caixa de entrada dos recipients sem rejeição ou sem serem marcadas como spam. Opcional. <a href="../../delivery/using/about-deliverability.md">Saiba Mais</a> <br /> </td> 
   <td> Todos </td> 
  </tr> 
  <tr> 
   <td> Gerenciamento de Cupom<br /> </td> 
   <td> Cria um conjunto de cupons para adicionar às próximas ofertas de marketing. Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/personalize/personalized-coupons.html?lang=pt-BR" target="_blank">Saiba Mais</a> <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Renderização da Caixa de Entrada (IR)<br /> </td> 
   <td> Permite que você visualize a mensagem enviada nos diferentes contextos em que ela pode ser recebida e verificar a compatibilidade nos principais desktops e aplicativos. Opcional. <a href="../../delivery/using/inbox-rendering.md">Saiba Mais</a><br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Marketing Central/Local (Marketing Distribuído)<br /> </td> 
   <td> Implementa campanhas cooperativas entre entidades centrais (sede, departamentos de marketing etc.) e entidades locais (pontos de vendas, agências regionais etc.). Opcional. <a href="https://experienceleague.adobe.com/docs/campaign/automation/distributed-marketing/about-distributed-marketing.html?lang=pt-BR" target="_blank">Saiba Mais</a><br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> Conectores CRM<br /> </td> 
   <td> Fornece vários conectores CRM para vincular sua plataforma Adobe Campaign a sistemas de terceiros.  <a href="../../platform/using/crm-connectors.md">Saiba Mais</a> <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Conectores do Web Analytics <br /> </td> 
   <td> Permite que o Adobe Campaign e o Adobe Analytics interajam por meio do pacote Web Analytics connectors. Não compatível com mensagens transacionais (pacote do centro de mensagens). <a href="../../integrations/using/gs-aa.md">Saiba Mais</a><br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> Integração com o AEM<br /> </td> 
   <td> Permite gerenciar o conteúdo dos deliveries de email, bem como os formulários diretamente no Adobe Experience Manager, para se beneficiar das funcionalidades de edição de conteúdo do AEM, bem como das capacidades de delivery do Adobe Campaign. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">Saiba mais</a> (documentação do Campaign v8) <br /> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Integração de públicos compartilhados da Adobe Experience Cloud<br /> </td> 
   <td> Permite trocar e compartilhar públicos/segmentos com soluções e aplicativos da Adobe CX Enterprise. Exige IMS. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">Saiba mais</a> (documentação do Campaign v8) <br /> </td> 
   <td> Marketing<br /> </td> 
  </tr> 
  <tr> 
   <td> Integração com a Adobe Experience Cloud<br /> </td> 
   <td> Permite importar e exportar públicos/segmentos de diferentes soluções da CX Enterprise para o Adobe Campaign. Opcional. <a href="../../integrations/using/configuring-ims.md#installing-the-package">Saiba Mais</a> </td> 
   <td> Marketing</td> 
  </tr> 
  <tr> 
   <td> Regulamento de proteção de dados de privacidade<br /> </td> 
   <td> Contém funcionalidades adicionais para ajudar na conformidade com a privacidade no Campaign Classic. <a href="https://helpx.adobe.com/br/campaign/kb/acc-privacy.html">Saiba Mais</a> <br /> </td> 
   <td> Todos</td> 
  </tr> 
  <tr> 
   <td> Transferência para Mid-Sourcing <br /> </td> 
   <td> Detalha a instalação e a configuração de um servidor mid-sourcing, bem como a implantação de uma instância que permite a terceiros enviar mensagens no modo mid-sourcing. Opcional. <a href="../../installation/using/mid-sourcing-server.md">Saiba Mais</a> <br /> </td> 
   <td> Marketing </td> 
  </tr> 
  <tr> 
   <td> Plataforma Mid-sourcing<br /> </td> 
   <td> Essa configuração é uma solução intermediária ideal entre uma configuração hospedada (ASP) e a internalização. Os componentes de execução voltados para o exterior são executados em um servidor "mid-sourcing" hospedado na Adobe Campaign. Opcional. <a href="../../installation/using/mid-sourcing-server.md">Saiba Mais</a> <br /> </td> 
   <td> Mid-sourcing </td> 
  </tr> 
  <tr> 
   <td> Suporte ao AMP<br /> </td> 
   <td> Permite usar o novo AMP interativo para formato de email e enviar emails dinâmicos. Opcional. <a href="https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/emails/defining-interactive-content" target="_blank">Saiba Mais</a> <br /> </td> 
   <td> Todos </td> 
  </tr> 
  <tr> 
   <td> Conector ACS (desaprovado)<br /> </td> 
   <td> Vincula o Adobe Campaign v7 e o Adobe Campaign Standard. É um recurso integrado no Campaign v7 que replica automaticamente os dados no Campaign Standard, unindo o melhor das duas aplicações. Opcional.<br /> </td> 
   <td> Marketing </td> 
  </tr> 
 </tbody> 
</table>

### Pacote do Centro de mensagens {#message-center-package}

Você deve instalar canais de entrega (Email, Canal móvel, canal de aplicativo móvel, LINE etc.) antes de instalar as mensagens transacionais (pacote do centro de mensagens). Se você tiver iniciado um projeto do Centro de mensagens somente de email e precisar adicionar um novo canal posteriormente, siga estas etapas:

1. Instale o novo canal, por exemplo, o **Canal móvel**, usando o assistente de importação de pacote ( **[!UICONTROL Tools > Advanced > Import package > Adobe Campaign package]**).
1. Importe o arquivo ( **[!UICONTROL Tools > Advanced > Import package > File]**) e selecione:

   ```
   \datakit\nms\[Your language]\package\messageCenter.xml
   ```

1. No **[!UICONTROL XML data content to import]**, mantenha somente o modelo de entrega do Centro de Mensagens correspondente ao canal relacionado. Por exemplo, se você tiver adicionado o **Canal móvel**, mantenha somente o elemento **entidades** correspondente ao modelo **[!UICONTROL Mobile transactional message]** (smsTriggerMessage). Caso tenha adicionado o **Canal de Aplicativo Móvel**, mantenha somente os modelos de **mensagem transacional do iOS** (iosTriggerMessage) e **mensagem transacional do Android** (androidTriggerMessage).

   ![](assets/messagecenter_install_channel.png)


### Configuração do canal [!DNL LINE]{#line-package}

Para configurar o canal [!DNL LINE], primeiro instale o pacote [!DNL LINE].

No contexto de uma configuração mid-sourcing, é necessário:

* Instale o pacote [!DNL LINE] nas instâncias Marketing e MID

* Configure a conta externa [!DNL LINE] na instância mkt para apontar para a instância mid alterando o modo de entrega. [Saiba mais](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/send/other-channels/line#configure-line-external){target="_blank"} (documentação do Campaign v8)

* Configure as credenciais [!DNL LINE] na conta externa na instância MID.

>[!CAUTION]
>
>Os modelos de entrega do Centro de Mensagens para o canal [!DNL LINE] não estarão disponíveis se os pacotes do Centro de Mensagens forem instalados antes de [!DNL LINE].