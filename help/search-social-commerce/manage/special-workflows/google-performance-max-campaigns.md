---
title: '[!DNL Google Ads] Kampagnen mit maximaler Leistung implementieren'
description: Erfahren Sie mehr über den Workflow zum Einrichten von Kampagnen mit dem Typ [!DNL Google Ads] „Performance Max“.
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: e8b0ea68e69738457b4cd7b7384209ff92216736
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# [!DNL Google Ads] Kampagnen mit maximaler Leistung implementieren

In [!DNL Google Ads] Kampagnen mit dem Typ „Performance Max“ richten Sie keine Anzeigengruppen, Anzeigen oder Schlüsselwörter ein. Stattdessen geben Sie in den Kampagneneinstellungen eine oder mehrere Asset-Gruppen an, zu denen Überschriften, Beschreibungen und hochgeladene Bilder, Logos und [!DNL YouTube videos] gehören. [!DNL Google Ads] kombiniert die Assets automatisch, um Anzeigen basierend auf dem Kanal bereitzustellen (z. B. [!DNL YouTube], [!DNL Gmail] oder [!DNL Search]).

In der Ansicht [!UICONTROL Manage] > [!UICONTROL Campaigns] können Sie Ihre bestehenden Performance Max-Kampagnen mit Leistungsdaten im Tabellen- und Trend-Diagrammformat anzeigen. Leistungsdaten auf Kampagnenebene sind auch in Berichten und in Adobe Analytics (für Werbetreibende mit einer [Analytics-Integration](/help/integrations/analytics/overview.md)) verfügbar. Leistungsdaten der Asset-Gruppe sind in &quot;[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)&quot; verfügbar. Um Leistungsdaten für Kampagnen mit dem Status „Performance Max“ in [!DNL Analytics] anzuzeigen, muss die Kampagne den [aktualisierten AMO-ID-Trackingcode](https://experienceleague.adobe.com/en/docs/analytics/components/dimensions/amo-id#dimension-items) verwenden (mit dem die Kampagnen-ID und die Anzeigengruppen-ID verfolgt werden).

>[!NOTE]
>
>* Sie können Bilder und Logos hochladen oder aus Ihren [!UICONTROL Asset Library] auswählen. Links zu [!DNL Google Merchant Center] Produkt-Feeds werden nicht unterstützt.
>* Es sind nur erforderliche Einstellungen verfügbar. Für optionale Einstellungen melden Sie sich beim Editor [!DNL Google Ads] an.
>* Die Auflistung von Gruppen wird nicht unterstützt. Um Daten für die Auflistungsgruppen zu verwalten und anzuzeigen, melden Sie sich beim Editor [!DNL Google Ads] an.

## Schritte zum Einrichten von [!DNL Google Ads] Kampagnen mit maximaler Leistung

Sie können Kampagnen mit dem Typ „Performance Max“ einzeln über die Ansicht [!UICONTROL Manage] > [!UICONTROL Campaigns] einrichten.

1. [Erstellen Sie eine Kampagne](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create), wobei **[!UICONTROL Campaign Type]** auf der Registerkarte [!UICONTROL Basic Settings] auf **[!UICONTROL Performance Max]** gesetzt ist.

   Legen Sie die Einstellungen auf den Registerkarten [!UICONTROL Campaign Details], [!UICONTROL Budget Options], [!UICONTROL Campaign Targeting] und [!UICONTROL URL Options] fest. Geben Sie auf der Registerkarte [!UICONTROL Additional Campaign Information] optional **[!UICONTROL Negative Keywords]** ein, geben Sie **[!UICONTROL Negative Websites]** ein und/oder überschreiben Sie die **[!UICONTROL Campaign Tracking]** Optionen.

1. Erstellen Sie im Abschnitt [!UICONTROL Asset Groups] in den Kampagneneinstellungen Asset-Gruppen und geben Sie Assets für die Kampagne an:

   1. Legen Sie die Einstellungen für die erste Asset-Gruppe fest, einschließlich Bildern, Logos und optionalen [!DNL YouTube] Videos. Sie können Bilder und Logos hochladen oder aus Ihren [!UICONTROL Asset Library] auswählen. Für Videos können Sie URLs eingeben oder Videos aus Ihren [!UICONTROL Asset Library] auswählen.

      Unter [Beschreibungen der Einstellungen der Asset-Gruppen](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md) finden Sie weitere Informationen zu den Anforderungen und Spezifikationen.

   1. Fügen Sie bei Bedarf weitere Asset-Gruppen hinzu.

1. Klicken Sie auf **[!UICONTROL Review and Save]**, überprüfen Sie die Einstellungen und klicken Sie dann auf **[!UICONTROL Create]**.

1. (Optional) Fügen Sie die Kampagne zur Optimierung einem hybriden Portfolio hinzu.

## Best Practices

* Organisieren Sie jede Asset-Gruppe um ein gemeinsames Design, z. B. eine Produktkategorie oder einen Servicetyp. Sie können Assets in derselben Gruppe kombinieren, um eine Anzeige zu erstellen. Stellen Sie daher sicher, dass sie zusammenarbeiten. Stellen Sie eine Vielzahl von hochwertigen Text-, Bild- und Video-Assets bereit, um mehr Anzeigenformate und Inventar zu unterstützen. Siehe [!DNL Google Ads]-Hilfe &quot;[Funktionsweise von Asset-Gruppen](https://support.google.com/google-ads/answer/10724748?hl=en)&quot;.

* Führen Sie neue Kampagnen für mindestens sechs Wochen aus, um [!DNL Google Ads] Zeit für maschinelles Lernen zu geben, Daten zu sammeln und die Leistung zu optimieren, bevor Sie die Ergebnisse bewerten. Vermeiden Sie häufige Änderungen an Budgets, Bid-Strategien oder Kampagnenstatus während dieser anfänglichen Lernphase. Siehe [!DNL Google Ads]-Hilfe &quot;[Optimierungstipps für die Kampagne zur Leistungsmaximierung für alle Geschäftstypen](https://support.google.com/google-ads/answer/11385582?hl=en)&quot;.

## Interaktion mit Suchkampagnen

Performance Max-Kampagnen ergänzen Keyword-basierte Suchkampagnen. [!DNL Google Ads] legt fest, welche Anzeige geschaltet werden kann, wenn mehrere Kampagnen im selben Konto mit einer Suche übereinstimmen:

* Ein geeignetes exaktes Übereinstimmungsschlüsselwort, das mit dem Suchbegriff identisch ist, hat Vorrang vor Kampagnen mit maximaler Leistung. Dies ist keine generelle Voreinstellung für Suchbegriffe jedes Übereinstimmungstyps.

* Identische Phrasen und allgemeine Übereinstimmungsschlüsselwörter und Themen zur Leistungsmaximierung haben die nächste Prioritätsstufe. Für Kandidaten, die nicht mit dem Suchbegriff identisch sind, berücksichtigt [!DNL Google Ads] die Relevanz. Wenn Kandidaten die gleiche Priorität haben, wird die Anzeige mit dem höchsten Anzeigenrang priorisiert.

* Für Suchvorgänge, die sowohl für [!DNL AI Max] Suchbegriffe als auch für die maximale Leistung geeignet sind, verwendet [!DNL Google Ads] den Anzeigenrang, um die bereitgestellte Anzeige auszuwählen.

Diese Präferenzen hängen von der Eignung ab. Budgetbeschränkungen, Zielgruppenbestimmung, geringes Suchvolumen oder nicht genehmigte Anzeigen oder Landingpages können die Bereitstellung einer Suchkampagne verhindern. Die Voreinstellungen gelten auch nicht für Shopping-Anzeigenformate.

Details und Ausnahmen finden Sie in der [!DNL Google Ads]-Hilfe &quot;[Informationen zur Priorisierung von Anzeigengruppen und Asset-Gruppen innerhalb eines Google Ads-Kontos](https://support.google.com/google-ads/answer/2756257?hl=en)&quot; und &quot;[Häufig gestellte Fragen zu KI-Max für Suchkampagnen](https://support.google.com/google-ads/answer/15913066?hl=en)&quot;.

## Maximale Leistung für Reiseziele in [!DNL Google Ads]

[!DNL Google Ads] bietet auch maximale Leistung für Reiseziele, um Hotels dabei zu helfen, Buchungen über ihre Werbekanäle hinweg zu fördern. Diese Kampagnen verwenden eigentumsspezifische Asset-Gruppen und können Bilder, Überschriften, Beschreibungen und URLs aus Hoteldaten vorschlagen. Sie können in [!DNL Google Ads] Eigenschaftenlisten erstellen oder ein vorhandenes [!DNL Hotel Center]-Konto verknüpfen und objektspezifische Berichte verwenden, um die Leistung der einzelnen Hotels zu bewerten. Richten Sie Reisezielkampagnen direkt in [!DNL Google Ads] ein. Informationen zur Einrichtung und Berichterstellung für einzelne Immobilien finden Sie in der [!DNL Google Ads]-Hilfe &quot;[Informationen zur maximalen Leistung bei Reisezielen](https://support.google.com/google-ads/answer/12200336?hl=en)&quot; und &quot;[Informationen zum Onboarding von Reisezielen](https://support.google.com/google-ads/answer/12415140?hl=en)&quot;.
