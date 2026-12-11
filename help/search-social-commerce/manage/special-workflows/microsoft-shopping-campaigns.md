---
title: '[!DNL Microsoft Advertising] Einkaufskampagnen implementieren'
description: Erfahren Sie mehr über den Workflow zum Einrichten von [!DNL Microsoft Advertising] Einkaufskampagnen.
exl-id: fd10237b-864d-4808-8644-3fcb18edebde
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2SXWaNmPPcXmljB2DUKq9DNWgPv9Qb-0t3SJcdO6aR8'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 0%
---
# [!DNL Microsoft Advertising] Einkaufskampagnen implementieren

Anzeigen in Shopping-Kampagnen verwenden Daten über Produkte in Ihrem vorhandenen [!DNL Microsoft Merchant Center]-Produkt-Feed anstelle von Keywords, um zu entscheiden, wie und wo Ihre Anzeigen angezeigt werden sollen.

[!DNL Microsoft] Shopping-Kampagnen zielen auf die [!DNL Microsoft Advertising Shopping Network] ab. Die Einstellungen für Shopping-Kampagnen umfassen ein angegebenes Land, in dem die Produkte verkauft werden, sowie eine Priorität ([!DNL High], [!DNL Medium] oder [!DNL Low]). Sie können optional Ihren Bestand filtern, um Produkte mit bestimmten Attributen anzuzeigen, und bestimmte Standorte und Gerätetypen ansprechen oder ausschließen.

Sie können steuern, welche Produkte mit Ihren Shopping-Anzeigen angezeigt werden, indem Sie *[Produktgruppen](/help/search-social-commerce/manage/product-groups-manage.md)* mit mehreren Ebenen auf Anzeigengruppenebene einrichten. Produktgruppen basieren auf beliebigen Produktattributen (Kategorie, Produkttyp, Marke, Bedingung, Produkt-ID und benutzerdefinierte Beschriftungen). Sie können bis zu sieben Ebenen von Produktgruppen erstellen, die Sie ein- oder von einem Angebot ausschließen können, ohne &quot;[!UICONTROL All Products]&quot;. Sie können Gebote auf der niedrigsten Ebene der Produktgruppen festlegen und dasselbe Gebot für alle passenden Produkte verwenden. Wenn dasselbe Produkt in mehr als einer Kampagne enthalten ist, verwendet [!DNL Microsoft Advertising] zuerst die Priorität auf Kampagnenebene, um zu bestimmen, welche Kampagne (und das zugehörige Angebot) für die Anzeigenauktion infrage kommt. Wenn alle Kampagnen dieselbe Priorität haben, ist die Kampagne mit dem höchsten Angebot geeignet.

## Schritte zum Einrichten von [!DNL Microsoft Advertising] Shopping-Kampagnen

Sie können Shopping-Kampagnen mithilfe von [Inventar-Feed-Vorlagen](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) für [!DNL Microsoft Advertising] (veraltete Benutzeroberfläche), mithilfe von [Bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md) oder einzeln einrichten. Die folgenden Anweisungen enthalten Links zum Erstellen einzelner Entitäten.

1. Richten Sie Ihr [!DNL Microsoft Merchant Center]-Konto ein und füllen Sie es mit Produktdaten.

1. [Search, Social und Commerce dürfen Daten vom  [!DNL Microsoft Merchant Center] Konto](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account) herunterladen.

1. [Erstellen Sie eine Kampagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create), wobei **[!UICONTROL Campaign Type]** auf der Registerkarte [!UICONTROL Basic Settings] auf **[!UICONTROL Shopping Network]** gesetzt ist.

1. [Erstellen Sie innerhalb der Kampagne eine Anzeigengruppe](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) und legen Sie den Standardwert **[!UICONTROL Bid]** auf der Registerkarte [!UICONTROL Budget Options] fest.

   Sie können das Standardangebot für einzelne Produktgruppen überschreiben.

1. Erstellen Sie Produktgruppen für die Anzeigengruppe:

   1. [Produktgruppe &quot;[!UICONTROL All Products]&quot; erstellen](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).

   1. (Optional) [Erstellen von untergeordneten Produktgruppen](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   1. (Optional) Erstellen Sie [Produktanzeigen](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) mit [Promotion-Zeilen, die in jeder Shopping-Anzeige](/help/search-social-commerce/manage/ads/ad-settings-microsoft-product.md) innerhalb der Anzeigengruppe enthalten sein können.

      Microsoft Advertising generiert für jede Anzeige dynamisch die Anzeigenkopie und die Landingpage-URL.

      >[!NOTE]
      >
      >Auch wenn die Anzeigengruppe keine Anzeigenentitäten enthält, zeigt [!DNL Microsoft Advertising] weiterhin Anzeigen für die Produkte an.

1. (Optional) Zum Nachverfolgen von Klicks auf die Anzeige erstellen Sie eine Tracking-URL im [Tracking-Vorlagenformat für Shopping-Anzeigen](/help/search-social-commerce/tracking/formats-click-tracking-microsoft.md). Es empfiehlt sich, die Tracking-URL zu **[!UICONTROL Tracking Template]** in den Einstellungen für das Konto, die Kampagne oder die Produktgruppe hinzuzufügen. Für eine einfachere Wartung fügen Sie sie auf der höchstmöglichen Ebene hinzu.

   Alternativ können Sie die Tracking-URL den Produktdaten im Konto [!DNL Microsoft Merchant Center] hinzufügen. Fügen Sie dazu die Tracking-URL zusammen mit dem Wert im Feld „link“ bzw. „mobile_link“ in die benutzerdefinierte Spalte &quot;[bingads_redirect](https://help.ads.microsoft.com/#apex/3/en/51084)&quot; im Produkt-Feed ein. Der Wert im Feld „bingads_redirect“ ersetzt die Werte in den Feldern „link“ und „mobile_link“. Mit dieser Methode generierte URLs enthalten keine Tracking-Parameter, die in den Such-, Social- und Commerce-Konto- oder Kampagneneinstellungen angegeben sind.

1. Überwachen der Leistung durch [Generieren](/help/search-social-commerce/reports/management/report-manage.md) von &quot;[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)&quot;.

1. Bei Bedarf:

   1. [Bearbeiten Sie die Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit), um das Kampagnenbudget anzupassen.

      Wenn die Kampagne Teil eines Portfolios ist, ermöglicht die Portfolioeinstellung &quot;[!UICONTROL Auto adjust campaign budget limits]&quot; Search, Social und Commerce die Optimierung der Budgets für alle Kampagnen im Portfolio.

   1. [Maximales Angebot für bestehende Produktgruppen anpassen](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [Produktgruppen löschen](/help/search-social-commerce/manage/product-groups-manage.md#node-delete), für die keine Anzeigen mehr erstellt werden sollen, oder eine [neue &quot;[!UICONTROL All Products]&quot; Produktgruppe hinzufügen](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) oder [neue untergeordnete Produktgruppen hinzufügen](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child), um Anzeigen für zusätzliche Produkte zu erstellen.

>[!NOTE]
>
>* Die erforderlichen Felder zum Verwalten von [!DNL Microsoft Shopping] Kampagnen und Produktgruppen mithilfe von [Bulksheets](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-microsoft.md) und [Inventar-Feed-Vorlagen](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-microsoft-shopping.md) (veraltete Benutzeroberfläche) anzeigen.
>* Weitere Informationen zu [!DNL Microsoft Shopping] Kampagnen finden Sie in der [[!DNL Microsoft Advertising] Dokumentation](https://help.ads.microsoft.com/#apex/3/en/50903).
