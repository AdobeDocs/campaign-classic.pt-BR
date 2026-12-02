---
product: campaign
title: Propriedades do relatório
description: Saiba mais sobre as configurações de propriedades do relatório
badge-v8: label="Also applies to v8" type="Positive" tooltip="Also applies to Campaign v8"
feature: Reporting, Monitoring
exl-id: dfa9d329-1086-4f6d-9d03-df159cad5495
TQID: 'https://experienceleague.adobe.com/NAcXKBNoDJRopQf-QpqnFhwxFRvvScp7xShJotE0s1A'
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
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
source-git-commit: 00c9aab788ae3d4fb600d08b9ab9604e3a14d7af
workflow-type: ht
source-wordcount: '448'
ht-degree: 100%
---
# Propriedades do relatório{#properties-of-the-report}



É possível personalizar e configurar completamente seu relatório para atender qualquer necessidade. Para fazer isso, edite suas propriedades. As propriedades do relatório são acessadas por meio do botão **[!UICONTROL Properties]** localizado acima do gráfico de sequência de atividades.

![](assets/s_ncs_advuser_report_properties_01.png)

As propriedades gerais estão descritas abaixo. Os recursos avançados configurados nas guias **[!UICONTROL Parameters]**, **[!UICONTROL Variables]** e **[!UICONTROL Scripts]** estão descritos [nesta seção](../../reporting/using/advanced-functionalities.md).

## Propriedades gerais {#overall-properties}

Na guia **[!UICONTROL General]** das propriedades do relatório, é possível editar as configurações listadas abaixo:

* O rótulo e o nome interno do relatório. O **[!UICONTROL Internal name]** é usado no URL final do relatório. Não deve ser alterado após a criação do relatório.

* A **Pasta** do relatório é selecionada durante a criação do relatório. Uma prática recomendada é criar uma pasta dedicada para relatórios personalizados para que eles não sejam misturados com [relatórios integrados](../../reporting/using/about-campaign-built-in-reports.md).

* O **Armazenamento** é selecionado ao criar o relatório. Para alterar a tabela que o relatório aborda, clique no ícone **[!UICONTROL Select link]** à direita do campo **[!UICONTROL Document type]**.

  ![](assets/s_ncs_advuser_report_properties_02.png)

* Os parâmetros do **Controle de acesso**. Essas configurações estão descritas abaixo.

## Controlar acesso ao relatório {#report-accessibility}

Um relatório pode ser acessado no console do Adobe Campaign ou com um navegador da web. Nesse caso, pode ser necessário configurar o controle de acesso do relatório conforme mostrado abaixo.

![](assets/s_ncs_advuser_report_properties_02b.png)

As opções possíveis são:

* **[!UICONTROL Anonymous access]**: essa opção permite acesso irrestrito ao relatório. No entanto, nenhuma manipulação é possível.

  As permissões do operador técnico &quot;webapp&quot; são usadas para exibir os elementos do relatório. Saiba mais [nesta seção](../../platform/using/access-management-operators.md).

* **[!UICONTROL Access control]**: esta opção permite que os operadores do Adobe Campaign acessem o relatório quando estiverem conectados.
* **[!UICONTROL Specific account]**: a opção permite executar o relatório com os direitos do operador, selecionados no campo **[!UICONTROL Operator]**.

## Traduzir seu relatório {#report-localization}

É possível configurar os idiomas para os quais deseja que o relatório seja traduzido. Para fazer isso, clique na guia **[!UICONTROL Localization]**.

![](assets/s_ncs_advuser_report_properties_06.png)

O idioma de edição é o idioma em que você escreve. Após adicionar um idioma, a subguia aparece na página de edição do relatório.

![](assets/s_ncs_advuser_report_properties_05a.png)

>[!NOTE]
>
>Para obter mais informações sobre a localização de páginas da web no Campaign, consulte [esta seção](https://experienceleague.adobe.com/pt-br/docs/campaign/campaign-v8/content/web-forms/translating-a-web-form){target="_blank"} (documentação do Campaign v8).

## Personalizar a renderização do HTML {#personalizing-html-rendering}

Na guia **[!UICONTROL Rendering]**, é possível personalizar o modo de exibição de dados da página. É possível selecionar:

* O tipo de navegação no relatório: por botões ou links.
* A posição padrão dos rótulos para elementos do relatório. Essa posição pode ser sobrescrita em cada elemento.
* O modelo ou tema usado para gerar páginas de relatório.

![](assets/s_ncs_advuser_report_properties_08.png)

## Personalização da página de erro {#personalizing-the-error-page}

A guia **[!UICONTROL Error page]** permite configurar a mensagem que aparecerá no caso de erro na exibição do relatório.

É possível definir textos e vinculá-los a identificadores específicos para gerenciar a localização do relatório. Para obter mais informações, consulte [Adicionar um cabeçalho e um rodapé](../../reporting/using/element-layout.md#adding-a-header-and-a-footer).

![](assets/s_ncs_advuser_report_properties_11.png)
