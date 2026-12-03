---
title: Konversionsereignis für [!DNL ChatGPT Ads] erstellen
description: Erfahren Sie, wie Sie ein pixelbasiertes Konversionsereignis erstellen, um ChatGPT-Werbekampagnen zu verfolgen oder zu optimieren.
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
source-wordcount: '198'
ht-degree: 0%
---
# Konversionsereignis für [!DNL ChatGPT Ads] erstellen

*Beta-Funktion*

Ein Konversionsereignis definiert eine Website-Aktion, die für Ihre [!DNL ChatGPT Ads] Kampagnen gemessen werden soll. Wenn Sie eine [Kampagne](campaign-manage.md#campaign-settings) konfigurieren, können Sie Konversionsereignisse auswählen, um zu definieren, welche Website-Aktionen als Konversionen für die Kampagne gezählt werden sollen.

Bevor Sie ein Ereignis erstellen, [erstellen Sie ein Tracking-Pixel](conversion-pixel-create.md) für dasselbe Konversations-Werbekonto, das als Quelle der Konversionsaktivität verwendet werden soll.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü auf **[!UICONTROL Conversions]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Conversion Events]**.

1. Klicken Sie auf **[!UICONTROL Create event]**.

1. Ereigniseinstellungen angeben:

   * **[!UICONTROL Conversion name]:** Geben Sie einen Namen mit 1-30 Zeichen ein. Dieser Name wird bei der Berichterstellung und bei der Kampagneneinrichtung angezeigt.

   * **[!UICONTROL Data source]:** Select : Der Pixel, der das Ereignis sendet.

   * **[!UICONTROL Base event]:** Select die nachzuverfolgende Aktion, z. B. *Bestellung erstellt* oder *Lead erstellt*. Um eine benutzerdefinierte Aktion anzugeben, wählen Sie **[!UICONTROL Enter custom event]** aus und geben Sie dann **[!UICONTROL Custom event name]** ein. Verwenden Sie 1-64 Kleinbuchstaben, Zahlen, Unterstriche (`_`) oder Bindestriche (`-`). Ein benutzerdefinierter Ereignisname darf weder ein integrierter Ereignisname noch `custom` sein.

   * **[!UICONTROL Attribution window]:** Select *7 Tage*, *14 Tage* oder *30 Tage* (Standard).

1. Klicken Sie auf **[!UICONTROL Create event]**.

>[!MORELIKETHIS]
>
>* [Über [!DNL ChatGPT Ads] in DSP](about.md)
>* [Tracking-Pixel erstellen](conversion-pixel-create.md)
>* [Konversative Anzeigenkampagnen verwalten](campaign-manage.md)
