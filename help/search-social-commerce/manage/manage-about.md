---
title: Über die Verwaltung von Kampagnen und Portfolios
description: Erfahren Sie, wie Werbenetzwerkkonten, Kampagnen, Tracking und Portfoliooptimierung zusammenarbeiten und wie Sie die Leistung überwachen und verbessern können.
feature: Search Campaign Management, Search Portfolios
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '789'
ht-degree: 0%
---
# Über die Verwaltung von Kampagnen und Portfolios

*Beta-Funktion*

Search, Social und Commerce bieten Kampagnenverwaltung, Leistungsberichte und Portfoliooptimierung in einer einzigen Oberfläche. Je nach Anzeigennetzwerk und Kampagnentyp können Sie Kampagnendaten synchronisieren, Kampagnenkomponenten erstellen und bearbeiten, Konversionen verfolgen und Gebote, Budgets oder Bid-Strategieziele optimieren. Unter [Unterstützte Inventarisierung](/help/search-social-commerce/introduction/supported-inventory.md) finden Sie die für jedes Werbenetzwerk verfügbaren Funktionen.

Das Menü [!UICONTROL Manage] bietet Zugriff auf Ihre Konten, Kampagnen, Anzeigengruppen, Anzeigen, Keywords, Produktgruppen und Portfolios. Ihre Berechtigungen bestimmen, welche Ansichten und Aktionen verfügbar sind. Eine vollständige Menüorganisation finden Sie unter &quot;[Organisation der Benutzeroberfläche](/help/search-social-commerce/getting-started/user-interface.md)&quot;.

## So passen Konten, Kampagnen und Portfolios zusammen

* **Netzwerk-Konten für Anzeigen** verbinden die Daten Ihres Advertisers mit Suche, Social und Commerce. [Zu den Kontotypen](/help/search-social-commerce/manage/accounts/ad-network-account-about.md) gehören Konten, die über eine API-Verbindung synchronisiert wurden, Konten, für die Sie Daten hochladen, und vorlagenbasierte Tracking-Konten. Der Kontotyp bestimmt, ob Sie Daten synchronisieren, Kampagnen verwalten oder die Portfoliooptimierung verwenden können.

* **Kampagnen** enthalten die Anzeigen und andere Komponenten, die für die Bereitstellung Ihrer Werbung verwendet werden. Für unterstützte Kampagnentypen können Sie [Kampagnen](/help/search-social-commerce/manage/campaigns/campaign-manage.md) und ihre Komponenten über die [!UICONTROL Manage] Ansichten erstellen und verwalten. Sie können [Bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md) auch für unterstützte Massenvorgänge verwenden.

* **Portfolios** gruppieren geeignete Kampagnen, um sie auf ein gemeinsames Geschäftsziel und ein gemeinsames Budget oder Leistungsziel hin zu optimieren. Eine Kampagne kann nur zu einem Portfolio gehören und alle Kampagnen in einem Portfolio müssen dieselbe Währung verwenden. Siehe &quot;[Informationen zu Portfolios](/help/search-social-commerce/manage/portfolios/portfolio-about.md)&quot;.

Die Zuweisung von Portfolio ist optional. Sie können Kampagnen verfolgen und Berichte dazu erstellen, ohne sie einem Portfolio zuzuweisen. Nicht alle Werbenetzwerke, Kampagnentypen oder Bid-Strategien unterstützen die Portfoliooptimierung.

## Kampagnendaten synchronisieren

Für -Konten, die über eine API verbunden sind, ruft Search, Social und Commerce unterstützte Kampagnenstruktur- und Leistungsdaten aus dem Werbenetzwerk ab. Änderungen, die Sie an unterstützten Kampagnenkomponenten in Search, Social und Commerce vornehmen, werden an das Werbenetzwerk gesendet.

Bei Bedarf können Sie [eine manuelle Synchronisierung anfordern](/help/search-social-commerce/manage/accounts/api-accounts/sync-api-accounts.md). Wenn ein Konto nicht mehr synchronisiert wird, überprüfen Sie seine [Authentifizierung und den Zugriffsstatus](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#authentication-status).

Daten-Upload-Konten und Nur-Tracking-Konten werden nicht mit dem Werbenetzwerk synchronisiert. Befolgen Sie den Workflow für den [Kontotyp](/help/search-social-commerce/manage/accounts/ad-network-account-about.md), um Kampagnen- und Leistungsdaten bereitzustellen.

## Einrichten von Tracking und Optimierung

[Durch das Tracking](/help/search-social-commerce/tracking/tracking-about.md) werden Kampagnenaktivitäten mit den Konversionen verbunden, die für Ihr Unternehmen wichtig sind. Je nach Implementierung können Konversionsdaten aus Adobe Advertising-Tags, einer Adobe Analytics-Integration, dem Anzeigen-Netzwerk-Tracking oder Daten-Feeds stammen. Konfigurieren Sie das Klick-Tracking und das Konversions-Tracking nach Bedarf für Ihre Implementierung und validieren Sie die Daten, bevor Sie sie zur Optimierung verwenden.

In [!UICONTROL Goals] > [!UICONTROL Conversions] können Sie [die für den Advertiser nachverfolgten Konversionsmetriken überprüfen und ihre Sichtbarkeit steuern](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md). Verwenden Sie die entsprechenden Metriken in Ihren [Zielen](/help/search-social-commerce/goals/objectives/objective-about.md).

Um die Portfoliooptimierung zu aktivieren, erstellen [Sie ein Portfolio](/help/search-social-commerce/manage/portfolios/portfolio-create.md), weisen Sie eine objektive und geeignete Kampagne zu und konfigurieren Sie deren Ausgaben- und Optimierungseinstellungen. Ein aktives Portfolio sammelt und modelliert Leistungsdaten. Wenn die Daten und Einstellungen fertig sind, [ändern Sie den Portfoliostatus in „Optimiert](/help/search-social-commerce/manage/portfolios/portfolio-change-status.md)&quot;, um mit der Optimierung zu beginnen. Die durchgeführten Aktionen hängen vom Portfoliotyp und den [Kampagnen-Bid-Strategien](/help/search-social-commerce/manage/portfolios/portfolio-about.md#optimization-by-bid-strategy) ab.

Eine detaillierte Einrichtungssequenz finden Sie unter &quot;[Einrichten von Werbenetzwerkkonten und Kampagnen](/help/search-social-commerce/getting-started/campaign-implementation-overview.md)&quot;.

Informationen zur Einrichtung und zum Launch von Portfolios finden Sie unter [Überblick über das Starten und Verwalten von Portfolios](/help/search-social-commerce/manage/portfolios/portfolio-launch-manage.md).

## Überwachen der Kampagnen- und Portfolioleistung {#monitor-performance}

Das Account-Team, die Agentur oder der Advertiser ist für die Überwachung der Leistung und die Vornahme von Anpassungen gemäß den Bedingungen der Service-Vereinbarung verantwortlich. Routinemäßig:

* Überprüfen Sie die Kampagnen- und Kontoleistung in den [!UICONTROL Manage] Ansichten. [Spalten, Filter und Datumsbereiche anpassen](/help/search-social-commerce/common-tasks/data-views/data-views-about.md), um sich auf die wichtigen Metriken und Entitäten zu konzentrieren.

* Verwenden Sie [!UICONTROL Dashboard] > [!UICONTROL Overview], um [Portfoliotrends und Leistungsänderungen zu überwachen](/help/search-social-commerce/dashboard/dashboard-overview.md).

* [Benutzerdefinierte Warnhinweise](/help/search-social-commerce/common-tasks/alerts-manage.md) auf Bedingungen überprüfen, die eine Untersuchung erfordern.

* [Berichte erstellen](/help/search-social-commerce/reports/management/report-manage.md) für Kampagnen-, Keyword-, Anzeigen- und Portfolio-Performance. Für Portfolios [Leistungsdetails](/help/search-social-commerce/manage/portfolios/portfolio-details.md) überprüfen, einschließlich der tatsächlichen Leistung und Modellgenauigkeit.

* Verwenden Sie [Simulationen](/help/search-social-commerce/plan/simulations/simulation-about.md), falls verfügbar, um die prognostizierten Auswirkungen verschiedener Ausgabenniveaus zu bewerten.

* Untersuchen Sie die Unterschiede zwischen den gemeldeten Konversionen und den Quelldaten. Siehe Anleitungen für [!DNL Google Ads]- und [!DNL Microsoft Advertising]-Konversionsdaten in den entsprechenden Links.

Eine Anleitung zur portfoliospezifischen Überwachung und Anpassung finden Sie unter &quot;[Überwachung und Verwaltung der Portfolioleistung](/help/search-social-commerce/manage/portfolios/portfolio-monitor-manage-performance.md)&quot;.

## Anpassen von Kampagnen und Portfolios

Je nach Leistung und Änderungen Ihrer Geschäftsziele müssen Sie möglicherweise Folgendes tun:

* Kampagneneinstellungen bearbeiten, Kampagnenkomponenten erstellen oder anhalten, Keyword-Sets verfeinern oder verschiedene Anzeigen testen. Die verfügbaren Aktionen hängen vom Anzeigennetzwerk und Kampagnentyp ab.

* Überprüfen Sie die geografische Ausrichtung, die Zielgruppe und die Platzierung mithilfe der entsprechenden Managementansichten und -berichte.

* [Kampagnenzuweisungen ändern](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-portfolio), wenn eine Kampagne mit einem anderen Portfolio optimiert werden soll. Wenn Sie eine Kampagne einem anderen Portfolio zuweisen, wird sie aus dem vorherigen Portfolio entfernt.

* [Bearbeiten Sie die Portfolioeinstellungen](/help/search-social-commerce/manage/portfolios/portfolio-edit.md), einschließlich des Ziels, der Ausgabenstrategie, der Einschränkungen oder der Optimierungskontrollen, je nach Ihrem Produktprofil.

* [Änderungsverlauf](/help/search-social-commerce/reports/history-logs.md) bei der Untersuchung von Leistungsänderungen überprüfen.

>[!MORELIKETHIS]
>
>* [Netzwerkkonten und Kampagnen für Werbeanzeigen einrichten](/help/search-social-commerce/getting-started/campaign-implementation-overview.md)
>* [Unterstütztes Inventar](/help/search-social-commerce/introduction/supported-inventory.md)
>* [[!DNL Google Ads] Konversionsdaten in Search, Social und Commerce](/help/search-social-commerce/tracking/google-conversion-data.md)
>* [[!DNL Microsoft Advertising] Konversionsdaten in Search, Social und Commerce](/help/search-social-commerce/tracking/microsoft-conversion-data.md)
