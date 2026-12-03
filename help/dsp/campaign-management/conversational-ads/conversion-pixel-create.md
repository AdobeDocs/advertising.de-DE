---
title: Tracking-Pixel für [!DNL ChatGPT Ads] erstellen
description: Erfahren Sie, wie Sie ein Tracking-Pixel erstellen und seinen Code kopieren, um die Website-Aktivität für ChatGPT-Anzeigen zu messen.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 0%
---
# Tracking-Pixel für [!DNL ChatGPT Ads] erstellen

*Beta-Funktion*

Erstellen Sie ein Tracking-Pixel, um die Website-Aktivität an [!DNL ChatGPT Ads] zu senden. Ein Pixel gehört zu einem [Werbekonto für Konversationen](account-manage.md) und kann nicht für mehrere Konten freigegeben werden. Nach dem Erstellen des Pixels [erstellen Sie ein Konversionsereignis, das das Pixel &#x200B;](conversion-event-create.md) verwendet. Jede Kampagne kann Konversionsereignisse angeben, die für optimiert oder verfolgt werden sollen.

Diese Tracking-Pixel werden getrennt von den Konversionsmetriken in der Ansicht [!UICONTROL Settings] > [!UICONTROL Conversions] von DSP verwaltet.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü auf **[!UICONTROL Conversions]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Pixels]**.

1. Klicken Sie auf **[!UICONTROL Create pixel]**.

1. Geben Sie **[!UICONTROL Pixel name]** mit 3-30 Zeichen ein.

1. Klicken Sie auf **[!UICONTROL Create pixel]**.

1. Klicken Sie im Dialogfeld **[!UICONTROL Copy pixel code]** auf **[!UICONTROL Copy pixel code]**, um den Code zu kopieren.

   Sie können auch auf **[!UICONTROL Copy pixel ID]** klicken, um die ID separat zu kopieren.

1. Klicken Sie auf **[!UICONTROL Done]**.

1. Fügen Sie den Pixel-Code zu jeder Seite Ihrer Website hinzu, auf der Sie die Aktivität messen möchten.

Informationen zur Implementierung des Pixels und zum Senden von Ereignissen finden Sie in der Dokumentation zur [!DNL OpenAI] [Konversionsmessung](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}.

Als Nächstes erstellen [Sie ein Konversionsereignis, das das Pixel &#x200B;](conversion-event-create.md) verwendet.

>[!MORELIKETHIS]
>
>* [Über [!DNL ChatGPT Ads] in DSP](about.md)
>* [Konversionsereignis erstellen](conversion-event-create.md)
>* [Konversative Anzeigenkampagnen verwalten](campaign-manage.md)
