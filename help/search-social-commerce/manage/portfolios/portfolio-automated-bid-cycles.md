---
title: Automatisierte Gebotszyklen für Portfolios
description: Erfahren Sie, wann sich Angebote, Angebotsanpassungen und Kampagnenbudgets für optimierte Portfolios ändern können.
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
source-wordcount: '360'
ht-degree: 0%
---
# Automatisierte Gebotszyklen für Portfolios

Search, Social und Commerce können Gebote und automatische Gebotsanpassungen für CPC-Kampagnen in optimierten Portfolios zu folgenden Zeiten ändern. Alle Zeiten befinden sich in der Zeitzone des Werbetreibenden.

## Ausführung von Gebots- und Angebotsanpassungen {#bid-execution}

| Ausführungszeit | Anwendbare Portfolios | Bedingungen |
| --- | --- | --- |
| 00:00 (Mitternacht) | Alle geeigneten optimierten Portfolios | Der reguläre tägliche Angebotsausführungszyklus beginnt. |
| 07:00-11:00, stündlich | Mögliche alte Portfolios auf Keyword-Ebene mit aktivierter Intraday-Optimierung | Änderungen werden nach Bedarf für Gebotseinheiten in [!DNL Google Ads]- und [!DNL Microsoft Advertising]-Kampagnen vorgenommen. |
| 12:00 Uhr (mittags) | Geeignete optimierte Portfolios | Wenn [!UICONTROL Automatically adjust campaign budget limits] aktiviert ist, können Änderungen des Ausgabenziels, die um 11:30 Uhr vorgenommen wurden, Budget- und Angebotsänderungen zwischen den regulären Ausführungszyklen erfordern. Bei Portfolios mit Intraday-Optimierung wird dieser Zyklus übersprungen, wenn keine Angebotsänderungen erforderlich sind. |
| 13:00-17:00, stündlich | Mögliche alte Portfolios auf Keyword-Ebene mit aktivierter Intraday-Optimierung | Änderungen werden nach Bedarf für Gebotseinheiten in [!DNL Google Ads]- und [!DNL Microsoft Advertising]-Kampagnen vorgenommen. |

Wenn automatische Geräte-, Standort- oder Zielgruppen-Gebotsanpassungen aktiviert sind, können sich die relevanten Anpassungen zu denselben Ausführungszeiten ändern.

>[!NOTE]
>
>Gebote und Gebotsanpassungen werden nicht geändert, wenn die Trends stabil sind und mit Prognosen konsistent sind oder wenn Änderungen keine Auswirkungen auf den Umsatz haben. Sie werden auch nicht geändert, wenn das Portfolio aufgrund von Null-Impression-Geboten um mehr als 20 % zu viel ausgibt.

## Kampagnenbudgetanpassungen {#budget-adjustments}

Wenn [!UICONTROL Automatically adjust campaign budget limits] aktiviert ist, beginnen die Kampagnenbudgetanpassungen um 21:00 Uhr, bevor das reguläre Angebot ausgeführt wird. Änderungen am Ziel der Portfolioausgaben zwischen den regulären Ausführungszyklen können auch eine Anpassung des Kampagnenbudgets am Mittag erforderlich machen.

Bei Portfolios mit alten Keywords auf Keyword-Ebene mit [!UICONTROL Enable Intraday Model And Optimize] werden erforderliche Änderungen an [!DNL Google Ads] und [!DNL Microsoft Advertising] Kampagnenbudgets in der folgenden Stunde, also zur vollen Stunde, ausgeführt, anstatt bis Mittag zu warten. Beispielsweise kann eine Änderung um 10:30 Uhr zu einer Haushaltsanpassung um 11:00 Uhr führen.

Hybride Portfolios verfügen über eine separate Option [!UICONTROL Enable Intraday Pacing], mit der Kampagnenbudgets mehrmals täglich angepasst werden. Dies ist nicht der alte Ausführungsplan für Intraday-Gebote. Die Anwendbarkeit und einen Überblick über beide Optionen finden Sie unter &quot;[Informationen zu Portfolios](portfolio-about.md#intraday-bidding)&quot;.

Sie können Angebotsänderungen mithilfe von &quot;[Änderungsverlauf und Änderungsverlauf eines Portfolios anzeigen](portfolio-view-change-history.md)&quot; überprüfen.

>[!MORELIKETHIS]
>
>* [Portfolios](portfolio-about.md)
>* [Portfolio-Einstellungen](portfolio-settings.md)
>* [Änderungsverlauf und Gebotsänderungsverlauf eines Portfolios anzeigen](portfolio-view-change-history.md)
>* [Portfolioleistung überwachen und verwalten](portfolio-monitor-manage-performance.md)
