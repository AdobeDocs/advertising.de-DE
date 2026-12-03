---
title: Über [!DNL ChatGPT Ads] in DSP
description: Erfahren Sie mehr über ChatGPT-Anzeigen in DSP, einschließlich Berechtigung, Onboarding, Adobe Analytics-Tracking, Abrechnung und Kampagnenverwaltung.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 0%
---
# Über [!DNL ChatGPT Ads] in DSP

*Beta-Funktion*

Durch die Integration von [!DNL Adobe] DSP mit [!DNL OpenAI Ads] können Sie [!DNL ChatGPT Ads] Chatkartenanzeigen ausführen, die in [!DNL ChatGPT] Konversationen angezeigt werden. Für diese Funktion erstellt DSP ein Werbekonto für Gespräche und kauft Medien im Namen Ihres Unternehmens. Der Zugriff auf das Werbekonto über ads.openai.com ist nicht möglich. Verwenden Sie diese Funktion, um KI-Medien zu testen, ohne eine direkte Beziehung zu [!DNL ChatGPT Ads] herzustellen.

Sie verwalten Ihre [!DNL ChatGPT Ads] Werbekonten für Konversationen - einschließlich ihrer Kampagnen, Anzeigengruppen und Anzeigen - getrennt von Ihren regulären DSP-Kampagnen, die anders strukturiert sind. Außerdem [zeigen Sie Leistungsdaten für [!DNL ChatGPT Ads] Kampagnen, Anzeigengruppen und Anzeigen](campaign-manage.md#campaign-views-about) getrennt von Ihren DSP-Kampagnen an.

Innerhalb von [!UICONTROL Conversational Ads] können Sie auch [Tracking-Pixel erstellen](conversion-pixel-create.md) und [Konversionsereignisse](conversion-event-create.md), [benutzerdefinierte Zielgruppen verwalten](audience-manage.md) und [den Änderungsverlauf anzeigen](change-history-view.md) für Ihre Konten.

## Eignung {#eligibility}

Die folgende Eigenschaft bestimmt die Eignung für diese Funktion:

* **Bestehende [!DNL Search, Social, & Commerce] Kunden:** Wenn Ihr Advertiser bereits [!DNL Search, Social, & Commerce] verwendet, dann erstellen und verwalten [seine [!DNL ChatGPT Ads] Kampagnen in Search, Social und Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md) anstatt in DSP.

* **Eingeschränkte Branchen:** Werbetreibende in allen Kategorien können Werbekonten für Konversationen erstellen. Eingeschränkte Kategorien wie Finanzdienstleistungen und Gesundheitswesen erfordern eine zusätzliche [!DNL OpenAI]-Überprüfung und werden von Fall zu Fall genehmigt. Die Kontoerstellung garantiert keine Bereitstellung von Werbung.

Wenn der ausgewählte Advertiser nicht infrage kommt, geben die Registerkarten [!UICONTROL Accounts] und [!UICONTROL Campaigns] den Grund an. Sie können mit dem Advertiser-Selektor immer noch zu einem anderen Advertiser wechseln.

Um die Funktion zu verwenden, wenden Sie sich an Ihr [!DNL Adobe]-Konto-Team, um mit dem Onboarding-Prozess zu beginnen.

## [!DNL Adobe Analytics]-Tracking für [!DNL ChatGPT Ads] {#analytics-tracking}

Mit einer [!DNL Adobe Analytics for Advertising]-Integration können Sie die Website-Aktivität messen, die Ihren [!DNL ChatGPT Ads]-Kampagnen in [!DNL Analytics] zugeordnet ist. DSP sendet die folgenden Informationen an [!DNL Analytics]: Ihre aggregierten Kampagnenmetriken (Impressionen, Klicks und Medienausgaben) und Klick-Tracker (einschließlich der eindeutigen Kennung [ef_id] und der Kennungen auf Anzeigenebene [ad ID, Anzeigengruppen-ID, Kampagnen-ID und Anzeigenkonto-ID]).

Bitten Sie Ihr [!DNL Adobe]-Konto-Team, zu bestätigen, dass die Integration des Advertisers für den Empfang von [!DNL ChatGPT Ads]-Daten konfiguriert ist. Zum Nachverfolgen und Berichten von Kampagnendaten geben Sie die [!DNL Analytics] Report Suites für jedes [!DNL ChatGPT Ads]-Konto an, anstatt die Report Suites zu verwenden, die bereits für die [!DNL Analytics]-Integration des Advertisers angegeben wurden.

Wenn Sie ein Konto erstellen oder bearbeiten, aktivieren Sie das Tracking und geben Sie die Report Suite in den [Kontoeinstellungen](account-manage.md#account-settings) an. Sie können in den [Kampagneneinstellungen](campaign-manage.md#campaign-settings) auch das Tracking für einzelne Kampagnen aktivieren oder deaktivieren.

Diese Einrichtung ist unabhängig von der Erstellung eines [!DNL OpenAI] [Tracking-Pixels](conversion-pixel-create.md) und [Konversionsereignisses](conversion-event-create.md).

## Fakturierung {#billing}

Die Nutzung von [!DNL ChatGPT Ads] wird Ihnen am Ende des Monats in Rechnung gestellt. Dabei werden die Abrechnungswährung und die Zeitzone für die Abrechnung für Ihr DSP-Konto verwendet (unabhängig von der [Währung und Zeitzone, die für das  [!DNL ChatGPT Ads] Konto](account-manage.md#account-settings) verwendet wurde). Bei Fragen zur Rechnungsstellung wenden Sie sich an Ihr [!DNL Adobe]-Konto-Team.

>[!MORELIKETHIS]
>
>* [Verwalten [!DNL ChatGPT Ads] Konversationsanzeigenkonten](account-manage.md)
>* [Verwalten [!DNL ChatGPT Ads] von konversativen Anzeigenkampagnen, Anzeigengruppen und Anzeigen](campaign-manage.md)
