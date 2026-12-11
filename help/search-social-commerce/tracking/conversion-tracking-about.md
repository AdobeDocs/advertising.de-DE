---
title: Konversionsverfolgungsoptionen für Suche, Social und Commerce
description: Erfahren Sie mehr über Konversionsverfolgungsoptionen für Search, Social und Commerce.
exl-id: 263da6a4-8d72-4882-8784-290a3be6f8fa
feature: Search Tracking
TQID: 'https://experienceleague.adobe.com/Zv-ncIkpwqM24hoF9I2T8Er9Qf8R0j2fJSSk4jI7HSo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 2206c6aa-b5c2-51b3-88e0-706d57048fe4
    internal-label: Search Tracking
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: ae9c98046013fddda4d90b2e1fc7f678049e56d6
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 0%
---
# Konversionsverfolgungsoptionen für Suche, Social und Commerce

Search, Social und Commerce können Konversionsdaten verwenden, die auf folgende Weise verfolgt werden:

* **Von Adobe Advertising verfolgte Konversionen:** Der Advertiser fügt auf jeder Konversionsseite ein Adobe Advertising-Tag zum Konversionstracking hinzu. Das Tag sendet die Konvertierungsdaten an einen Tracking-Server. Sie können entweder das ältere Pixel eines Drittanbieters oder das neuere Pixel eines Erstanbieters verwenden. Siehe &quot;[Vergleich jeder Konversionsverfolgungsmethode](#conversion-tracking-comparison)&quot; und &quot;[Generieren und Implementieren eines Adobe Advertising-Konversionsverfolgungstags](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md)&quot;.

* **Adobe Analytics-Konversionen:** Der Advertiser verwendet für alle Konversionen das Adobe Analytics-Tracking. Für diese Option ist eine Integration zwischen Adobe Advertising und Adobe Analytics erforderlich. Weitere Informationen finden Sie unter &quot;[Adobe Analytics-Konversionsverfolgung](conversion-tracking-analytics.md)&quot;.

* **[!DNL Google Analytics]Konversionen:** Der Advertiser verwendet das Tag [!DNL Google Analytics], um alle Konversionen zu verfolgen. Weitere Informationen zu den automatisch synchronisierten Konversionen finden Sie unter &quot;[[!DNL Google Ads] Konversionsdaten in Suche, Social und Commerce](google-conversion-data.md)&quot;.

* **[!DNL ChatGPT Ads]Konversionen:** Der Advertiser [&#x200B; erstellt und implementiert  [!DNL ChatGPT Ads] Pixel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md) und [erstellt Konversionsereignisse](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) für das Werbekonto. In der Ansicht [[!UICONTROL Campaigns] sind &#x200B;](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-view-about) [!DNL ChatGPT Ads] nachverfolgte Konversionen, Clickthrough-Konversionen und Durchsichtskonversionen verfügbar. Diese Einrichtung ist getrennt von der auf dem [Landingpage-Suffix basierenden Verfolgung und [!DNL Analytics] Berichterstellung](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#account-details).

* **Vom Advertiser verfolgte Konversionen:** (Nur Search-, Social- und Commerce-Clients) Der Advertiser stellt Search, Social und Commerce eine Feed-Datei mit einer beliebigen Kombination aus Online- und Offline-Konversionsdaten bereit. Siehe &quot;[Konversionsverfolgung mit einem EF-ID-Feed](feed-efid.md)&quot; und &quot;[Konversionsverfolgung mit einem Transaktions-ID-Feed](feed-transaction-id.md)&quot;.

## Vergleich der einzelnen Konversionsverfolgungsmethoden {#conversion-tracking-comparison}

Da die Richtlinien für Browser-Cookies immer strenger werden, ist es wichtig, Ihre aktuellen Tracking-Funktionen zu verstehen und längerfristig Ihre besten Optionen zu ermitteln.

| Tracking-Methode | Beschreibung | Einschränkungen | Vorteile | Empfohlen? |
|----|----|----|----|----|
| Adobe Analytics | Werbetreibende mit [Adobe Analytics für Advertising](https://experienceleague.adobe.com/docs/advertising/integrations/analytics/overview.html?lang=de) importieren ihre [!DNL Analytics] Standard- und benutzerdefinierten Ereignisse automatisch zu Berichts- und Optimierungszwecken nach Adobe Advertising. | <ul><li>[!DNL Safari] erlaubt nur einen siebentägigen Konversions-Lookback, der bei wiederholten Site-Besuchen während des Lookback-Fensters zurückgesetzt wird.</li><li> Für 2024 sind ähnliche Einschränkungen in [!DNL Chrome] zu erwarten.</li></ul> | <ul><li>Nahtlose Integration mit [!DNL Analytics]</li> <li>Siehe Paid-Search-Daten in [!DNL Analytics] Analysis Workspace</li><li>Vorteile jenseits der Paid Search</li></ul> | Ja |
| Legacy Adobe Advertising Pixel | Werbetreibende fügen ihren Konversionsseiten ältere Adobe Advertising-Bilder oder JavaScript-Pixel hinzu. Das Pixel wird ausgelöst, wenn ein Benutzer, der auf eine Anzeige geklickt hat, die Seite erreicht. Diese Methode beruht auf Drittanbieter-Cookies. | <ul><li>[!DNL Safari] blockiert mit dieser Methode das gesamte Konversions-Tracking.</li><li>Für 2024 sind ähnliche Einschränkungen in [!DNL Chrome] zu erwarten.</li></ul> | Das Pixel ist bereits implementiert. Sie müssen jedoch weiterhin [das zusätzliche ITP-Zuordnungs-Tag &#x200B;](itp-conversion-mapping-tag.md) implementieren.<br><br>Empfehlung: Wechseln Sie zum Erstanbieter-Pixel. | Nein |
| Adobe Advertising-First-Party-Pixel | Werbetreibende führen die folgenden Schritte aus: <ul><li>Implementieren Sie die JavaScript-Bibliothek für den [Adobe Experience Cloud ID (ECID)-Service](https://experienceleague.adobe.com/docs/id-service/using/intro/overview.html?lang=de) auf der gesamten Site.</li><li>Fügen Sie die Adobe Advertising [JavaScript-Tags mit ITP-Zuordnung](itp-conversion-mapping-tag.md) zu jeder Seite hinzu, die eine Landingpage sein könnte, indem Sie auf eine Suche klicken (idealerweise auf allen Seiten, da sich die Landingpages im Laufe der Zeit ändern können). Mit dem Tag kann Adobe Advertising ein Konversionsereignis verfolgen, das auf einer Seite auftritt, die große Zahlen auf der Landingpage in wissenschaftliche Notation konvertiert.</li><li>Fügen Sie den Konversionsseiten das Adobe Advertising [JavaScript Conversion Tracking-Tag v3](format-conversion-tag-jsv3.md) hinzu.</li></ul> | <ul><li>[!DNL Safari] erlaubt nur einen siebentägigen Konversions-Lookback, der bei wiederholten Site-Besuchen während des Lookback-Fensters zurückgesetzt wird.</li><li>Für 2022 sind ähnliche Einschränkungen in [!DNL Chrome] zu erwarten.</li></ul> | [!DNL Safari] verfolgt Konversionen während des siebentägigen Lookbacks. Da der Lookback bei wiederholten Site-Besuchen während des Lookback-Fensters zurückgesetzt wird, wirkt sich die Einschränkung nicht auf alle [!DNL Safari] Benutzenden aus. | Nein |
| EFID-Feed | Die Suchkonten des Advertisers sind so eingerichtet, dass sie Ziel-URLs/endgültige URLs mit eindeutigen Adobe Advertising-IDs (Token) generieren. Wenn ein(e) Benutzende(r) auf eine Anzeige klickt, erstellt Adobe Advertising eine eindeutige ID (`EFID`) und zeigt sie am Ende der endgültigen URL an. Das Client-System des Advertisers erfasst die EFID als eindeutige Kennung für Konversionen, die aus dem Klick resultieren, und sendet sie in einem Umsatz-Feed an Adobe Advertising, der die EFID, das Transaktionsdatum und die Konversionsmetrik enthält. Adobe Advertising verwendet dann die EFID, um die Konvertierung mit dem ursprünglichen Klick abzugleichen. | <ul><li>Der Werbetreibende muss über eine Möglichkeit verfügen, die EFID zu erfassen und täglich automatisierte Feeds an Adobe Advertising zu senden.</li><li>Konversionen können bis zu 180 Tage lang (pro Adobe Advertising) oder entsprechend den Beschränkungen des Systems des Werbetreibenden verfolgt werden.</li></ul> | <ul><li>Diese Methode verwendet Erstanbieter-Konversionsdaten, sodass sie nicht von den Einschränkungen von Drittanbieter-Cookies betroffen ist.</li><li>Online- und Offline-Konversionen können in einem Feed gesendet werden.</li><li>Für die Site sind keine Code-Änderungen oder Tags erforderlich.</li></ul> | Ja |
| Transaktions-ID-Feed [Kombinations-Feed] | Werbetreibende fügen ihren Web-Seiten Adobe Advertising-Pixel hinzu, die einen Parameter für eine eindeutige Transaktions-ID (`ev_transid=&lt;transid&gt;`) enthalten, und Adobe Advertising erfasst die eindeutige Transaktions-ID, die beim Auslösen des Pixels erstellt wird. Das Client-System des Advertisers erfasst auch die [!UICONTROL Transaction ID] und sendet Adobe Advertising einen Umsatz-Feed für Offline-Konversionen mit übereinstimmenden [!UICONTROL Transaction ID] Werten | <ul><li>Wenn der Advertiser das veraltete Pixel verwendet, das von [!DNL Safari] nicht ausgelöst werden kann, wird die ID nicht erfasst, um sie für Offline-Daten zu verwenden.</li><li>Der Feed ist nicht automatisiert.</li></ul> | <ul><li>Wenn Sie das Erstanbieter-Pixel implementieren, wird das [!UICONTROL Transaction ID] in [!DNL Safari] erfasst.</li><li>Ermöglicht das Tracking von offline/genehmigten Konversionsereignissen.</li></ul> | Nein |
| [!DNL Google] Konversionen | Mit [!DNL Google Analytics] Tags verfolgte Konversionen werden automatisch über eine API-Verbindung in Adobe Advertising importiert. Jeder Konversionsname hat ein Präfix `&quot;GGL_&quot;`. | <ul><li>[!DNL Google] verfolgt normalerweise keine Offline-Daten.</li><li>[!DNL Microsoft Advertising] Konversionen sind nicht enthalten.</li></ul> | [!DNL Google] verwendet maschinelles Lernen, um &quot;[modellierte Konversionen](https://support.google.com/google-ads/answer/10081327)&quot; zu extrapolieren. | Nein |

<!--
| [!DNL Microsoft Advertising] Conversions | Conversions tracked with [!DNL Microsoft Advertising] universal event tags (UET) are automatically imported to Adobe Advertising via an API connection. Each conversion name has a &quot;???&quot; prefix. | [!DNL Microsoft Advertising] typically doesn't track offline data. [!DNL Google] conversions aren't included. | ?? | No |
-->

>[!MORELIKETHIS]
>
>* [Über Adobe Advertising-Konversionsverfolgungstags](/help/search-social-commerce/tracking/conversion-tracking-advertising.md)
>* [Adobe Analytics-Konversionsverfolgung](/help/search-social-commerce/tracking/conversion-tracking-analytics.md)
>* [Konversionsverfolgung mit einem EF-ID-Feed](/help/search-social-commerce/tracking/feed-efid.md)
>* [Konversionsverfolgung mit einem Transaktions-ID-Feed](/help/search-social-commerce/tracking/feed-transaction-id.md)
