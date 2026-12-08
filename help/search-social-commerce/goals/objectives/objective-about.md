---
title: (Neue Benutzeroberfläche) Über Ziele
description: Erfahren Sie mehr über Ziele, um Ihre Geschäftsziele zu erreichen.
feature: Search Objectives, Search Optimization
exl-id: 4e417307-1403-4420-85f9-2fa04c253b58
autotag-review: '2026-04-14T00:06:19.870Z'
TQID: 'https://experienceleague.adobe.com/fcdOJhTTB-IML-aownM6-vyYM4NJspKpCraypmuLooE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 2d3f1df6-4c6c-545b-abf7-bec5f20fd636
    internal-label: Search Objectives
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: e55292b5-d4a1-4c98-9c20-2a2c5bea07fb
    internal-label: Admin
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: aadb992d932eb9229dc4f8bc6974413a4dfa8ff2
workflow-type: tm+mt
source-wordcount: '556'
ht-degree: 0%
---
# (Neue Benutzeroberfläche) Über Ziele

<!-- no subfeature tag for objectives -->

*Beta-Funktion*

Ziele sind Ziele, die ein Werbetreibender setzt, um seine Geschäftsziele zu erreichen, z. B. um Gewinne zu maximieren oder ein bestimmtes Verkaufsziel zu erreichen. Sowohl Advertising Search, Social und Commerce als auch Advertising DSP verwenden Ziele:

* Jedes Portfolio von Search, Social und Commerce muss ein Ziel haben, damit die Optimierungsfunktion Klick- und Umsatzmodelle für das Portfolio erstellen kann.

* In DSP werden Ziele als benutzerdefinierte Ziele für DSP-Konten angezeigt, die mit Such-, Social- und Commerce-Konten verknüpft sind. Jedes Paket, das die Optimierungsziele „Höchste Rendite auf Werbeausgaben (ROAS)“ oder „Niedrigste Kosten pro Akquise (CPA)“ verwendet, muss ein benutzerdefiniertes Ziel enthalten, das zum Erreichen des übergeordneten Optimierungsziels beiträgt.

Ein Ziel besteht aus den zu verfolgenden und zu optimierenden Konversionsmetriken sowie den relativen Gewichtungen dieser Metriken. Angenommen, ein Online-Magazin mit zwei Online-Abonnementebenen und einer Print-Abonnementebene und dem Ziel „Gewinne maximieren“ hat drei Metriken: „Online-Basisabonnements“ mit einem Wert von 20 USD, „Online-Premium-Abonnements“ mit einem Wert von 40 USD und „Abonnements drucken“ mit einem Wert von 30 USD. Wenn das Magazin eine Gewichtung entsprechend dem einmaligen Geldwert des Abonnements angeben möchte, wären die relativen Gewichtungen der Metriken 1, 2 bzw. 1,5.

Für jede Metrik im Ziel haben Sie folgende Möglichkeiten:

* Konfigurieren Sie separate Gewichtungen für Konversionen von Mobilgeräten aus.

* Kennzeichnen Sie die Metrik als [!UICONTROL Goal]-Metrik oder als [!UICONTROL Assist]-Metrik.

* Wenden Sie Gewichtungsempfehlungen auf die Metriken an.

>[!NOTE]
>* (Suche, Social und Commerce) Sie können ein Ziel mit einem Portfolio verknüpfen, wenn Sie [das Portfolio erstellen](/help/search-social-commerce/manage/portfolios/portfolio-create.md) oder später [die Portfolioeinstellungen ändern](/help/search-social-commerce/manage/portfolios/portfolio-edit.md).
>* (Werbetreibende mit DSP-Konten, die mit Search-, Social- und Commerce-Konten verknüpft sind) In Advertising DSP können Sie ein Ziel als [benutzerdefiniertes Optimierungsziel](/help/dsp/campaign-management/packages/package-settings.md) für ein Paket mit Geschwindigkeit auf Paketebene auswählen.
>* Sie können dasselbe Ziel für mehrere Search-, Social- und Commerce-Portfolios und/oder mehrere DSP-Pakete verwenden.
>* Die Metriken für die einzelnen Ziele in der Ansicht [!UICONTROL Objectives] enthalten keine Daten aus DSP.

## Verfügbare Metriken

Sie können eine der folgenden Komponenten in Ihre Ziele einbeziehen:

* Metriken, die Adobe Advertising mithilfe des [Konversionsverfolgungspixels von Adobe Advertising](/help/search-social-commerce/tracking/conversion-tracking-advertising.md) verfolgt.

* [Vom Advertiser verfolgte Metriken aus Konversions-Feed-Dateien](/help/search-social-commerce/tracking/conversion-tracking-about.md).<!-- Search only, or might DSP-only clients also have these? -->

* (Werbetreibende mit [!DNL Adobe Analytics for Advertising]) [Konversions- und Site-Interaktionsmetriken wurden aus Adobe Analytics synchronisiert](/help/integrations/analytics/analytics-data-in-advertising.md).

  In Search, Social und Commerce werden die folgenden [Site-Interaktionsmetriken](/help/integrations/analytics/analytics-data-in-advertising.md) automatisch in die Portfolio-Angebotsalgorithmen einbezogen: `timespent_secs_1stvisit`, `timespent_secs_total`, `pageviews_1stvisit`, `pageviews_total` und `bounces`.

* [!DNL Google] Metriken:<!-- Search only, or might DSP-only clients also have these? -->

  * [[!DNL Google Ads] verfolgte Konversionen](/help/search-social-commerce/tracking/google-conversion-data.md) von synchronisierten [!DNL Google Ads] Konten.

  * (Werbetreibende mit [[!DNL Google Analytics] Integrationen](/help/search-social-commerce/legacy-ui/admin/data-sources/data-source-about.md)) Seitenansichten, Sitzungen, Absprungrate (berechnet als Absprünge/Sitzungen) und Sitzungsdauer.

    In Search, Social und Commerce werden diese Metriken automatisch in die Angebotsalgorithmen des Portfolios einbezogen.

## Option zum Hochladen von Zielen in die Werbenetzwerke

Sie können optional [die Ziele für die Portfolios des Kontos als Konversionen](objective-upload-to-networks.md) in  [!DNL Google Ads]  und/oder  [!DNL Microsoft Advertising]  hochladen, damit Sie sie für die Optimierung auf Kampagnen- oder Anzeigengruppenebene verwenden können. Wenn Sie die Option aktivieren, übergeben Search, Social und Commerce die gewichteten Umsatzdaten auf EF-ID-Ebene (Klick-ID) täglich an das Werbenetzwerk. Dabei werden alle vom Anzeigennetzwerk verfolgten Metriken weggelassen.

## Verfügbare Aktionen

* [Erstellen eines Ziels](objective-create.md) oder [Duplizieren eines vorhandenen Ziels](objective-create.md#objective-duplicate)

* [Bearbeiten eines Ziels](objective-edit.md)

* [Gewichtungsempfehlungen auf ein Ziel anwenden](objective-apply-weight-recommendations.md)

* [Exportieren einer objektiven Konfiguration in ein  [!DNL Microsoft Excel] Arbeitsblatt](objective-export.md)

* [Herunterladen von Leistungsdaten für Ziele](objective-download-performance-data.md)

* [Löschen eines Ziels](objective-delete.md)

>[!MORELIKETHIS]
>
>* [Ziel erstellen](objective-create.md)
>* [Ziel bearbeiten](objective-edit.md)
>* [Ziel löschen](objective-delete.md)
>* [Gewichtungsempfehlungen auf ein Ziel anwenden](objective-apply-weight-recommendations.md)
>* [Zieleinstellungen](objective-settings.md)
>* [Zielkonfiguration exportieren](objective-export.md)
>* [Leistungsdaten für Ziele herunterladen](objective-download-performance-data.md)
