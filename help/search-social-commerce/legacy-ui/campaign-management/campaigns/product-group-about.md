---
title: Über Shopping-Produktgruppen
description: Erfahren Sie mehr über Warengruppen in Shopping-Kampagnen.
exl-id: ae270935-1464-4393-8b8c-745fee077522
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/P3QrbE-JI1XMVzAqA4Pb8jO1t9bRNN-x1q0ehpBvaPw'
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
source-wordcount: '739'
ht-degree: 0%
---
# Über Shopping-Produktgruppen

Nur *[!DNL Google Ads]und [!DNL Microsoft Advertising] Einkaufskampagnen*

In Shopping-Kampagnen bestimmen Ihre Produktgruppen - nicht Keywords - die Produkte in Ihrem Merchant-Center-Konto, für die Shopping-Anzeigen angezeigt werden. Jede Produktgruppe basiert auf einem einzelnen Produktattribut (z. B. Kategorie, Produkttyp, Marke, Bedingung, Produkt-ID oder benutzerdefinierte Beschriftungen) und verwendet dasselbe Angebot für alle übereinstimmenden Produkte. Sie können Angebote für die Produkte in jeder Gruppe ein- oder ausschließen.

Sie konfigurieren Produktgruppen auf Anzeigengruppenebene, um zu bestimmen, welche Produkte in Ihren Merchant-Center-Konten in den Shopping-Anzeigen für die Anzeigengruppe angezeigt werden. Auch wenn die Anzeigengruppe keine Anzeigenentitäten enthält, zeigt das Anzeigennetzwerk weiterhin Anzeigen für die Produkte an.

Wenn dasselbe Produkt in mehr als einer Kampagne enthalten ist, verwendet das Anzeigennetzwerk zunächst die Kampagnenpriorität, um zu bestimmen, welche Kampagne (und das zugehörige Angebot) für die Anzeigenauktion geeignet ist. Wenn alle Kampagnen dieselbe Priorität haben, ist die Kampagne mit dem höchsten Angebot geeignet.

Weitere Informationen zu [!DNL Google] Shopping-Kampagnen und Anzeigen finden Sie unter &quot;[Implementieren [!DNL Google Ads] Shopping-Kampagnen](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)&quot; und in der Dokumentation zu [Google Ads](https://support.google.com/google-ads/answer/3455481?visit_id=638205553638977410-2592024034&rd=1). Weitere Informationen zu [!DNL Microsoft] Shopping-Kampagnen finden Sie unter &quot;[Implementieren [!DNL Microsoft Advertising] Shopping-Kampagnen](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)&quot; und in der [[!DNL Microsoft Advertising] Dokumentation](https://help.bingads.microsoft.com/#apex/3/en/50903/1-500).

>[!NOTE]
>
>Es ist keine Unterstützung für [!DNL Google Ads]-Auflistungsgruppen in Kampagnen mit dem Typ „Performance Max“ verfügbar, die Smart Shopping-Kampagnen ersetzen. Verwenden Sie den [!DNL Google Ads]-Editor, um Daten für die Auflistung von Gruppen zu verwalten und anzuzeigen.

## Produktgruppen-Hierarchie

Bevor Sie Produktgruppen mit bestimmten Attributen für eine Anzeigengruppe erstellen können, müssen Sie zunächst eine allumfassende Produktgruppe namens &quot;[!UICONTROL All Products]&quot; erstellen. Über diese übergeordnete Produktgruppe können Sie untergeordnete Produktgruppen für Produktuntergruppen erstellen, und Sie können untergeordnete Produktgruppen aus den untergeordneten Produktgruppen erstellen. Nachdem Sie die erste untergeordnete Produktgruppe für eine Anzeigengruppe erstellt haben, wird automatisch eine andere Produktgruppe namens &quot;[!UICONTROL Everything Else]&quot; mit dem Standardangebot für die Anzeigengruppe erstellt. Wenn Sie weitere Produktgruppen hinzufügen, wird die Gruppe &quot;[!UICONTROL Everything Else]&quot; entsprechend angepasst, sodass sie alle Produkte umfasst, die nicht zu einer anderen Produktgruppe gehören.

Innerhalb einer Anzeigengruppe können Sie bis zu sieben Ebenen von Produktgruppen (ohne &quot;[!UICONTROL All Products]„) erstellen, um Angebote ein- oder auszuschließen, wobei eine oder mehrere Produktgruppen auf jeder Ebene auf dasselbe Attribut abzielen (z. B. [!UICONTROL Brand]=Acme für eine Produktgruppe und [!UICONTROL Brand]=AcmePlus für eine andere auf derselben Ebene). Übergeordnete Produktgruppen werden als Unterteilungen bezeichnet. Die unterste Ebene der Unterteilung wird als Einheit bezeichnet. Sie können Gebote und Tracking-Vorlagen auf Einheitenebene festlegen oder Gebote vollständig ausschließen. Der gesamte Satz aktiver Produktgruppen für eine Anzeigengruppe wird hierarchisch angewendet, um die geeigneten Produkte zu bestimmen. Wenn Sie beispielsweise [!UICONTROL All Products] in [!UICONTROL Brand]=AcmeBasic und [!UICONTROL Brand]=AcmePlus unterteilen und dann jede dieser Produktgruppen weiter in [!UICONTROL Condition]=New unterteilen und Angebote festlegen, können nur neue Produkte mit den Marken AcmeBasic und AcmePlus beworben oder von Anzeigen ausgeschlossen werden.

![Beispiel eines Produktgruppensatzes](/help/search-social-commerce/assets/product-group-list.png "Beispiel eines Produktgruppensatzes")

![Beispielhierarchie der Produktgruppen](/help/search-social-commerce/assets/product-group-tree.png "Beispielhierarchie der Produktgruppen")

## Die Ansicht [!UICONTROL Product Groups]

In der Ansicht [!UICONTROL Search, Social, & Commerce] > [!UICONTROL Campaigns] > [!UICONTROL Campaigns] > [!UICONTROL Product Groups] können Sie Produktgruppen erstellen und bearbeiten sowie Produktgruppen und ihre untergeordneten Produktgruppen löschen.

## Tracking- und Leistungsdaten für Shopping-Produktgruppen

(Konten/Kampagnen mit der Tracking-Option &quot;[!UICONTROL EF Redirect]„) Damit Search, Social und Commerce Konversionen für Produktgruppen verfolgen können, [generieren Sie mit dem Tracking-URLs-Tool Tracking-URLs für Produktgruppen](/help/search-social-commerce/legacy-ui/tools/click-tracking-url-generate.md) und führen Sie dann einen der folgenden Schritte aus:

* (Erforderlich für [!DNL Google Ads]; Best Practice für [!DNL Microsoft Advertising]) Fügen Sie die Tracking-URL zum Feld [!DNL Tracking Template] in den Einstellungen für das Konto, die Kampagne oder die Produktgruppe hinzu. Fügen Sie sie für eine einfachere Wartung auf der höchstmöglichen Ebene hinzu. Für das Konto oder die Kampagne angegebene Anlagenparameter sind nicht enthalten.

  >[!CAUTION]
  >
  >([!DNL Microsoft Advertising]) Verwenden Sie diese Option nur, wenn Sie die Tracking-URLs für Suche, Social und Commerce nicht in eine benutzerdefinierte Spalte im Produkt-Feed einfügen. In beiden Fällen enthalten die URLs zwei Umleitungen und führen zu fehlerhaften Links.

* ([!DNL Microsoft Advertising] allein) Fügen Sie die Tracking-URL den Produktdaten im [!DNL Microsoft Merchant Center]-Konto hinzu. Fügen Sie dazu die Tracking-URL zusammen mit dem Wert im Feld `link` bzw. `mobile_link` in eine benutzerdefinierte Spalte mit der Bezeichnung [`bingads_redirect`](https://help.ads.microsoft.com/#apex/3/en/51084/0) im Produkt-Feed ein. Mit dieser Methode generierte URLs enthalten keine Tracking-Parameter, die in den Konto- oder Kampagneneinstellungen in Search, Social und Commerce angegeben sind.

Sie können Daten zu Produktgruppen in [&#x200B; im [!UICONTROL Product Group Report]](/help/search-social-commerce/legacy-ui/reports/management/basic-advanced/product-group-report.md) anzeigen.

>[!MORELIKETHIS]
>
>* [Warenkorbgruppen verwalten](product-group-manage.md)
>* [[!DNL Google Ads] Produktgruppeneinstellungen](product-group-settings-google.md)
>* [Implementieren [!DNL Google Ads] von Einkaufskampagnen](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [[!DNL Microsoft Advertising] Produktgruppeneinstellungen](product-group-settings-microsoft.md)
>* [Implementieren [!DNL Microsoft Advertising] von Einkaufskampagnen](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
