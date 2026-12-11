---
title: '[!DNL Google Ads] Produktgruppeneinstellungen'
description: Verweisen Sie auf die Einstellungen für [!DNL Google Ads] Shopping-Produktgruppen.
exl-id: 2cfef9de-b265-4fa5-b1bd-84e6cba79914
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/TkiKzm1sNZZdcu1ghpySElcQb7OIjnNZVqsVqzrK2uE'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '274'
ht-degree: 0%
---
# [!DNL Google Ads] Produktgruppeneinstellungen

## „Alle Produkte“-Produktgruppen

**[!UICONTROL Condition]:** (Schreibgeschützt) Alle Produkte

**[!UICONTROL Bid]:** (Nur Produktgruppen enthalten) Die maximalen Kosten pro Klick (CPC), was der höchste Betrag ist, der für einen Anzeigenklick bezahlt werden muss. Dieser Wert wird nur für Einheiten ohne untergeordnete Produktgruppen verwendet und anstelle des Werts auf Anzeigengruppenebene.

<!-- **[!UICONTROL Tracking Template]:** -->

{{$include /help/_includes/tracking-template-google.md}}

Diese Vorlage überschreibt Vorlagen auf höheren Ebenen und wird nur für Einheiten ohne untergeordnete Produktgruppen verwendet.

## Alle anderen Produktgruppen

**[!UICONTROL Condition/Value]:** (Schreibgeschützt für vorhandene Produktgruppen) Die Zielgruppendimensionen. Geben Sie für neue Produktgruppen die Dimension ein, nach der Produkte ausgewählt werden sollen, sowie das Attribut, das für die ausgewählte Informationskategorie qualifiziert ist (z. B. „Acme“ bei der Zielgruppenbestimmung nach Marke oder „Neu“ bei der Zielgruppenbestimmung nach Bedingung).

Nachdem Sie eine Produktgruppe für bestimmte Produktdimensionen (d. h. nicht für „Alle Produkte„) erstellt haben, erstellt Search, Social und Commerce automatisch eine Produktgruppe für „Alles andere“.

Eine Liste der verfügbaren Produktdimensionen finden Sie unter &quot;[Kampagnen-Produktfilter kaufen](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/shopping-campaign-product-filters.md)&quot;. Die Liste der Dimensionen kann je nach Einstellung der Kampagne [!UICONTROL Inventory Filter] begrenzt sein.

**[!UICONTROL Excluded]:** (Optional für neue Produktgruppen; schreibgeschützt für bestehende Produktgruppen) Schließt Angebote auf Anzeigen für übereinstimmende Produkte aus.

**[!UICONTROL Bid]:** (Nur Produktgruppen enthalten) Die maximalen Kosten pro Klick (CPC), was der höchste Betrag ist, der für einen Anzeigenklick bezahlt werden muss. Dieser Wert wird nur für Einheiten ohne untergeordnete Produktgruppen verwendet und anstelle des Werts auf Anzeigengruppenebene.

<!-- **[!UICONTROL Tracking Template]:** -->

<!--
 ExL can't handle the same include twice in the same file, so using a snippet for the second occurrence.

{{$include /help/_includes/tracking-template-google.md}}
-->

{{tracking-template-google}}

Diese Vorlage überschreibt Vorlagen auf höheren Ebenen und wird nur für Einheiten ohne untergeordnete Produktgruppen verwendet.

>[!MORELIKETHIS]
>
>* [Informationen zu Warengruppen](product-group-about.md)
>* [Warenkorbgruppen verwalten](product-group-manage.md)
>* [Kampagnen-Produktfilter kaufen](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/shopping-campaign-product-filters.md)
>* [Implementieren [!DNL Google Ads] von Einkaufskampagnen](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
