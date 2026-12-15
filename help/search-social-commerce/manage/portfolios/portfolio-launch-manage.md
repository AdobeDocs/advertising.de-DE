---
title: Überblick über das Starten und Verwalten von Portfolios
description: Erfahren Sie mehr über die Ersteinrichtung und die laufenden Verwaltungsaufgaben für den Start und die Optimierung von Portfolios.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 0%
---
# Überblick über das Starten und Verwalten von Portfolios

Adobe Advertising arbeitet mit jedem Advertiser zusammen, um die Daten einzurichten, die zum Starten neuer Portfolios erforderlich sind. Nach dem Launch überwacht das Adobe-Account-Team, das Agency-Team oder der Advertiser die Portfolios und passt ihre Komponenten und Einstellungen nach Bedarf an die Ziele des Advertisers an. Die Verantwortung für diese Aufgaben hängt von der service level agreement ab.

Das Starten eines Portfolios bedeutet, seinen Status in „optimiert“ zu ändern, sodass Search, Social und Commerce beginnen, es zu optimieren. Die durchgeführten Aktionen hängen vom Portfoliotyp und den Kampagnen-Bid-Strategien ab. Siehe &quot;[Informationen zu Portfolios](portfolio-about.md#optimization-by-bid-strategy)&quot;.

Verwenden Sie den Lebenszyklus-Workflow [des Portfolios](#portfolio-workflow) für die Ersteinrichtung und die laufende Verwaltung. Spezifische Anleitungen für Portfolios mit Optimierung auf Kampagnen- und Anzeigengruppenebene finden Sie unter [Überlegungen zur Optimierung](#campaign-ad-group-optimization).

## Portfolio-Lebenszyklus-Workflow {#portfolio-workflow}

### Ersteinrichtung und Start {#initial-setup}

Sobald Kampagnendaten in Adobe Advertising verfügbar sind, verwenden Sie den folgenden Workflow. Die verknüpften Themen enthalten detaillierte Anweisungen und Anforderungen.

1. Erstellen Sie ein Geschäftsziel, es sei denn, Sie verwenden ein vorhandenes. Siehe &quot;[Ziel erstellen](/help/search-social-commerce/goals/objectives/objective-create.md)&quot;.

1. Erstellen Sie das Portfolio, weisen Sie dessen Ziel und Kampagnen zu und konfigurieren Sie dessen Einstellungen. Siehe &quot;[Portfolio erstellen](portfolio-create.md)&quot; und &quot;[Portfolio-Einstellungen](portfolio-settings.md)&quot;.

   Für Portfolios mit Optimierung auf Kampagnen- und Anzeigengruppenebene lesen Sie auch &quot;[Informationen zu Portfolios](portfolio-about.md#conversion-data)&quot;, um die Konversionsdatenanforderungen und die [Überlegungen zum Start](#launch-considerations) zu ermitteln.

1. (Optional; geeignete Gebotseinheiten in alten Portfolios auf Keyword-Ebene) Einrichten von Gebotsbeschränkungen. Siehe &quot;[Einschränkungen verwalten](/help/search-social-commerce/goals/constraints-manage.md)&quot;.

1. Sammeln von Klick- und Umsatzdaten und Festlegen einer Leistungsbasislinie vor der Optimierung. Siehe &quot;[Festlegen einer Grundlinie für die Portfolioleistung](portfolio-establish-baseline.md)&quot;.

1. Passen Sie die Portfolioeinstellungen an, wenn die Basisanalyse Änderungen erfordert. Siehe &quot;[Portfolio bearbeiten](portfolio-edit.md).“

1. Überprüfen Sie die Startanforderungen und ändern Sie dann den Status des aktiven Portfolios in **[!UICONTROL Optimized]**. Siehe &quot;[Status eines Portfolios ändern](portfolio-change-status.md)&quot;.

### Laufende Verwaltung {#ongoing-management}

Fahren Sie nach der Einführung mit der Bewertung der Ergebnisse fort und passen Sie das Portfolio nach Bedarf an:

* Tägliche Überwachung von Leistungsproblemen mit benutzerdefinierten Warnhinweisen. Überprüfen Sie die Portfolio-Performance, die enthaltenen Kampagnenentitäten und Berichte, um Trends zu bewerten.

* Überprüfen Sie die prognostizierte Leistung und Simulationen mindestens einmal wöchentlich und untersuchen Sie signifikante Unterschiede zwischen der tatsächlichen und der prognostizierten Leistung.

* Passen Sie das Portfoliobudget, das Ziel, die Modellierungsparameter und die eingeschlossenen Gebotseinheiten an, wenn sich die Geschäftsziele oder die Marktbedingungen ändern.

* Überprüfen und passen Sie bei geeigneten alten Portfolios auf Keyword-Ebene die Gebotsbeschränkungen nach Bedarf an.

* (Optional) Verwenden Sie Portfoliogruppen, um kombinierte Leistungsdaten anzuzeigen. Gruppen wirken sich nur auf das Reporting und nicht auf die Optimierung aus. Siehe &quot;[Portfoliogruppen verwalten](portfolio-group-manage.md)&quot;.

Informationen zur Überwachung der Kadenz, Berichte und Anleitungen für diese Änderungen finden Sie unter [Überwachung und Verwaltung der Portfolioleistung](portfolio-monitor-manage-performance.md).

#### Ändern des Portfoliostatus nach Bedarf {#manage-status}

Ändern Sie den Portfoliostatus, um die Modellierung und Optimierung anzuhalten oder fortzusetzen, oder löschen Sie ein inaktives Portfolio, wenn es nicht mehr benötigt wird.

Anweisungen finden Sie unter &quot;[Ändern des Status eines Portfolios](portfolio-change-status.md)&quot;. Die vollständigen Statusdefinitionen finden Sie unter &quot;[Portfolios](portfolio-about.md#portfolio-status)&quot;.

#### Wirksamwerden von Änderungen verstehen {#execution-timing}

Informationen zu den Ausführungszeiten von Angeboten, Angebotsanpassungen und Kampagnenbudgets finden Sie unter [Automatisierte Angebotszyklen für Portfolios](portfolio-automated-bid-cycles.md).

## Überlegungen zu Portfolios mit Optimierung auf Kampagnen- und Anzeigengruppenebene {#campaign-ad-group-optimization}

Die folgenden Überlegungen zu Launch und Tests ergänzen den [anfänglichen Einrichtungs- und Launch](#initial-setup)- und [laufenden Management](#ongoing-management)-Workflow für Portfolios mit Optimierung auf Kampagnen- und Anzeigengruppenebene. Eine Anleitung zur Verwendung dieser Optimierungsebenen finden Sie unter &quot;[Informationen zu Portfolios](portfolio-about.md#when-to-use)&quot;.

### Überlegungen zum Launch {#launch-considerations}

Verwenden Sie zunächst eine tägliche Ausgabenstrategie mit einem Ausgabenziel, das auf den letzten tatsächlichen Ausgaben und einem Kampagnenbudgetmultiplikator von 1,5-2,0 basiert. Ein Multiplikator ist keine harte Ausgabengrenze; verwenden Sie einen niedrigeren Wert, wenn der Markt volatil ist oder das Budget nicht flexibel ist. Informationen zur Berechnung der Kampagnenbudgetgrenzen finden Sie unter &quot;[Über Portfolios](portfolio-about.md#campaign-budgets)&quot;.

Deaktivieren Sie im Anzeigennetzwerk freigegebene Budgets und Strategien für freigegebene Angebote für Kampagnen, die dem Portfolio zugewiesen sind.

Bevor Sie die Optimierung aktivieren, befolgen Sie &quot;[Festlegen einer Grundlinie für die Portfolioleistung](portfolio-establish-baseline.md)&quot;.

### Optimierung von Tests {#testing}

Verwenden Sie einen Vor- und Nachtestvergleich, um die Auswirkungen einer Änderung der Angebotsstrategie von den Auswirkungen der Portfoliooptimierung zu unterscheiden.

#### [!DNL Google Ads] {#testing-google}

1. Testen Sie die Änderung der Kampagnen-Bid-Strategie von CPC zu Smart Bidding außerhalb von Portfolios.

1. Vergleich von Smart Bidding-Kampagnen außerhalb von Portfolios mit Kampagnen in Portfolios mit Optimierung auf Kampagnen- oder Anzeigengruppenebene.

>[!IMPORTANT]
>
>Verwenden Sie kein Testsetup, in dem die Kontroll- und Experiment-Kampagnen ein Budget gemeinsam haben oder durch das Ändern des Budgets einer Kampagne beide Budgets geändert werden. Search, Social und Commerce müssen Kampagnenbudgets unabhängig verwalten, um die Portfoliooptimierung zu testen.

#### [!DNL Microsoft Advertising] {#testing-microsoft}

Vergleichen Sie beim Testen des Ziel-Uploads die Leistung vor und nach dem Beginn der Kampagnen mit der Optimierung der hochgeladenen Zielmetriken. Messen Sie Änderungen des ROI und der Konversionsrate für diese Metriken im Anzeigennetzwerk.

Vermeiden Sie saisonale Zeiträume, große Budgetänderungen und Änderungen, die nichts mit dem Test zu tun haben, sodass der Vergleich die Auswirkungen der Verwendung der hochgeladenen Metriken isoliert.

Informationen zur Einrichtung des Ziel-Uploads finden Sie unter &quot;[Hochladen von Zielen in Werbenetzwerke aktivieren](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)&quot;.

>[!MORELIKETHIS]
>
>* [Portfolios](portfolio-about.md)
>* [Portfolio erstellen](portfolio-create.md)
>* [Etappe der Portfolioleistung festlegen](portfolio-establish-baseline.md)
>* [Portfolio bearbeiten](portfolio-edit.md)
>* [Status eines Portfolios ändern](portfolio-change-status.md)
>* [Portfolioleistung überwachen und verwalten](portfolio-monitor-manage-performance.md)
>* [Automatisierte Gebotszyklen für Portfolios](portfolio-automated-bid-cycles.md)
