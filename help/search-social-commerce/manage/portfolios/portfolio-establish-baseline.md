---
title: Etablierung einer Basis für die Portfolioleistung
description: Erfahren Sie, wie Sie historische Daten, Modellabdeckung und Simulationen auswerten können, bevor Sie ein Portfolio starten.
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
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---
# Etablierung einer Basis für die Portfolioleistung

Bevor Sie ein Portfolio starten, sollten Sie oder das Adobe Account Team eine Leistungsgrundlinie festlegen. Search, Social und Commerce verwenden historische Kosten- und Konversionsdaten, um die Performance zu prognostizieren. Daher benötigen sie genügend zuverlässige Daten, um Modelle zu erstellen und das Portfoliopotenzial mit dem aktuellen Budget oder Leistungsziel zu bewerten.

1. Daten sammeln und mit der Modellierung beginnen:

   * Vergewissern Sie sich, dass das Klick- und Konversions-Tracking implementiert ist und dass die Metriken im Ziel verfügbar sind. Siehe &quot;[Informationen zum Tracking für Search, Social und Commerce](/help/search-social-commerce/tracking/tracking-about.md)&quot;.

   * Setzen Sie das Portfolio auf **[!UICONTROL Active]**, um Daten ohne Optimierung zu modellieren. Siehe &quot;[Status eines Portfolios ändern](portfolio-change-status.md)&quot;.

   * Verwenden Sie in den Portfolioeinstellungen [!UICONTROL Start Modeling From], um das erste Datum mit vollständigen Daten auszuwählen, oder lassen Sie es leer, um mit der Modellierung zu beginnen, wenn das Portfolio aktiv wird. Schließen Sie bei Bedarf Datumsangaben mit ungenauen oder unvollständigen Daten aus.

   * Lassen Sie genügend Zeit, um repräsentative Daten zu erfassen. Für Werbetreibende, die ein pixelbasiertes Konversions-Tracking von Adobe Advertising verwenden, sollten die Daten mindestens 14 Tage lang erfassen. Auswertung der Simulationen vor dem Start mindestens zweiwöchige Daten verwenden.

   Wenn Sie Daten zu historischen Umsatz-Feeds für bestehende Anzeigennetzwerkkonten bereitstellen, ruft Search, Social und Commerce historische Klickdaten ab, wenn sie mit diesen Konten synchronisiert werden.

1. (CPC- und eCPC-Gebotseinheiten) Prüfen Sie, ob genügend Gebotseinheiten über Kosten- und Umsatzmodelle verfügen:

   * [Kostenmodellabdeckung](/help/search-social-commerce/glossary.md#c-d) zeigt an, dass die Gebotseinheiten ausreichend exponiert sind, um Kostenmodelle zu erstellen.

   * [Abdeckung des Umsatzmodells](/help/search-social-commerce/glossary.md#q-r) zeigt die Gebotseinheiten mit Umsatzmodellen an.

   Die angemessene Abdeckung hängt vom Budget, der Größe und dem Kampagnenmix des Portfolios ab. Es gibt nicht für jedes Portfolio einen Mindestprozentsatz. Beispielsweise kann ein Portfolio mit einem Tagesbudget von 10.000 USD und nur 10 modellierten Gebotseinheiten ein schlechter Launch-Kandidat sein, es sei denn, es enthält nur Markenbegriffe. Ein Portfolio mit Millionen von Gebotseinheiten, aber nur 1% Kostenmodellabdeckung und 0,05% Umsatzmodellabdeckung benötigen möglicherweise auch mehr Engagement vor dem Launch.

   Überprüfen Sie die Prognosen einzelner Gebotseinheiten und die historische Performance mit &quot;[Details zur Portfolioleistung anzeigen](portfolio-details.md)&quot;.

1. (CPC- und eCPC-Gebotseinheiten) Untersuchung unzureichender Modellabdeckung:

   * *Geringe Belichtung:* Geben Sie den relevanten Keywords genügend Impressionen und Klicks bei repräsentativen Bid-Levels, ohne wiederholt die Budgetlimits für Kampagnen zu erreichen. Erhöhen Sie die Gebote schrittweise und überwachen Sie die Ergebnisse.

   * *Modellabdeckung zu niedrigen Kosten:* Überprüfen Sie, ob niedrige Gebote oder begrenztes Marktvolumen die Exposition verhindern. Überprüfen Sie die Einstellungen für das Lernen und die Null-Impression-Exposition des Portfolios. Die aktuellen Steuerelemente sind [!UICONTROL Set Learning Budget] und [!UICONTROL Manually manage zero impression bid units]. Ihre Anwendbarkeit unterscheidet sich. Siehe &quot;[Informationen zu Portfolios](portfolio-about.md#learning-and-exposure)&quot;.

   * *Modellabdeckung mit niedrigem Umsatz:* Wenn das Portfolio Tausende von Gebotseinheiten enthält, die noch ausgewertet werden, sollten Sie mindestens eine weitere Woche warten, bevor Sie die Abdeckung erneut überprüfen. Wenn Kampagnenbudgets den Traffic einschränken, überprüfen Sie [!UICONTROL Automatically adjust campaign budget limits]. Wenn die Gebote zu niedrig sind, überprüfen Sie die Einstellungen für Lernen und Exposition.

   * *Geringes Umsatzpotenzial:* Entfernen Sie ineffektive Gebotseinheiten, fügen Sie relevante hinzu oder fügen Sie negative Keywords hinzu. Siehe &quot;[Überwachung und Verwaltung der Portfolioleistung](portfolio-monitor-manage-performance.md#bid-unit-set)&quot;.

   Lernprogramme und automatische Budgetanpassungen werden bei der Optimierung wirksam. Ein aktives Portfolio modelliert weiterhin Daten, ohne Angebote oder Budgets zu optimieren.

1. Überwachen der tatsächlichen Leistung mit &quot;[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)&quot;. Schließen Sie alle Konversionsmetriken in das Ziel des Portfolios ein.

1. Führen Sie eine benutzerdefinierte Simulation mit den aktuellen Einstellungen des Portfolios aus, um die Grundleistung zum aktuellen Budget oder Ziel zu schätzen.

   Zum Ausführen einer benutzerdefinierten Simulation ist die Berechtigung [!UICONTROL Create Simulation] erforderlich. Siehe &quot;[Simulationen von der Ansicht [!UICONTROL Portfolios] ausführen und herunterladen](portfolio-create-simulation.md#run-simulation)&quot;.

   Vergleichen Sie die Prognosen mit den historischen Ergebnissen und Erwartungen des Werbetreibenden. Wenn die erwartete Leistung geringer ist als erwartet, untersuchen und beheben Sie das Problem vor dem Start. Möglicherweise müssen Sie verschiedene Parameter in einer anderen Simulation testen und dann die Portfolioeinstellungen anpassen.

1. (Mehrere aktive oder optimierte Portfolios mit demselben Ziel und derselben Währung) Verwenden Sie [!UICONTROL Spend Planner], um die Budgetverteilung über den Portfoliosatz hinweg zu bewerten. Siehe &quot;[Verwenden von [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)&quot;.

Wenn die Baseline die geplante Strategie unterstützt und das Portfolio die Launch-Anforderungen erfüllt, ändern Sie seinen Status in **[!UICONTROL Optimized]**. Siehe &quot;[Überblick über das Starten und Verwalten von Portfolios](portfolio-launch-manage.md#initial-setup)&quot;.

>[!MORELIKETHIS]
>
>* [Portfolios](portfolio-about.md)
>* [Überblick über das Starten und Verwalten von Portfolios](portfolio-launch-manage.md)
>* [Portfolio-Einstellungen](portfolio-settings.md)
>* [Details zur Portfolioleistung anzeigen](portfolio-details.md)
>* [Simulationen über die Ansicht [!UICONTROL Portfolios] ausführen und herunterladen](portfolio-create-simulation.md)
>* [Portfolioleistung überwachen und verwalten](portfolio-monitor-manage-performance.md)
