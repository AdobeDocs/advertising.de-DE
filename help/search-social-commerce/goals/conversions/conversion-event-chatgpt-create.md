---
title: '[!DNL ChatGPT Ads]-Konversionsereignis erstellen'
description: Erfahren Sie, wie Sie ein Konversionsereignis für ein [!DNL ChatGPT Ads]-Konto erstellen und es mit einer Kampagne verknüpfen.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]-Konversionsereignis erstellen

*Anzeigen in [!DNL ChatGPT] sind eine Pilotfunktion von[!DNL OpenAI]*

Ein Konversionsereignis definiert die Aktion, die Sie messen möchten, z. B. einen Kauf oder eine Registrierung. Ereignis für ein [!DNL ChatGPT Ads]-Konto erstellen und dann mit einer Kampagne verknüpfen.

Bevor Sie beginnen, [erstellen und implementieren Sie ein Pixel](conversion-pixel-chatgpt-create.md) für das Konto. Das Erstellen eines Konversionsereignisses erfordert die Berechtigung zum Bearbeiten von Konversionen.

## Erstellen eines Konversionsereignisses

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Klicken Sie auf die Registerkarte **[!UICONTROL ChatGPT Ads]**.

1. Wählen Sie in der Liste **[!UICONTROL ChatGPT ad account]** das Konto aus.

1. Klicken Sie auf **[!UICONTROL Conversion Events]** und dann oben rechts auf **[!UICONTROL Create conversion event]**.

1. Geben Sie die Einstellungen für das [Konversionsereignis](#conversion-event-settings) an.

1. Klicken Sie auf **[!UICONTROL Create event]**.

Beim Erstellen eines Ereignisses in Search, Social und Commerce wird das Ereignis nicht auf Ihrer Website implementiert. Befolgen Sie die [!DNL OpenAI] [Anleitungen zur Konversionsmessung](https://help.openai.com/en/articles/20001409-conversion-measurement), um das entsprechende Ereignis von Ihrer Website aus zu senden.

## Einstellungen für Konversionsereignisse {#conversion-event-settings}

**[!UICONTROL Conversion name]:** Ein Name mit 1-30 Zeichen. Der Name wird in der Reporting- und Kampagneneinrichtung angezeigt.

**[!UICONTROL Data source]:** Das Pixel, das das Ereignis sendet. Select : Ein vorhandenes Pixel für das Konto. Wenn keine Pixel verfügbar sind, [erstellen Sie zuerst ein Pixel](conversion-pixel-chatgpt-create.md).

**[!UICONTROL Base event]:** Die nachzuverfolgende Aktion, z. B. *[!UICONTROL Order created]* oder *[!UICONTROL Registration completed]*.

Um ein benutzerdefiniertes Ereignis anzugeben, wählen Sie *[!UICONTROL Enter custom event]* aus und geben Sie den Ereignisnamen ein. Verwenden Sie 1-64 Kleinbuchstaben, Zahlen, Unterstriche oder Bindestriche. Der Name darf kein integrierter Ereignisname sein und muss mit dem benutzerdefinierten Ereignis übereinstimmen, das von Ihrer Website gesendet wird.

**[!UICONTROL Attribution window]:** Der Zeitraum, der zum Zuordnen von Konversionen zu Anzeigeninteraktionen verwendet wird: *[!UICONTROL 7 days]*, *[!UICONTROL 14 days]* oder *[!UICONTROL 30 days]*. Der Standardwert lautet *[!UICONTROL 30 days]*.

## Ereignis mit einer Kampagne verknüpfen

Wenn Sie [eine Kampagne erstellen oder bearbeiten](/help/search-social-commerce/manage/campaigns/campaign-manage.md), wählen Sie das Ereignis in **[!UICONTROL Conversion events]** auf der Registerkarte **[!UICONTROL Campaign Details]** aus.

* Wählen Sie für eine neue Kampagne mit dem Ziel *[!UICONTROL Conversions]* genau ein Ereignis aus. Sie können das Ereignis nach dem Speichern der Kampagne nicht mehr ändern.

* Für Kampagnen mit dem Ziel *[!UICONTROL Clicks]* oder *[!UICONTROL Reach]* können Sie optional mehrere Ereignisse auswählen.

Um die Konversionsleistung anzuzeigen, [fügen Sie die Konversionsmetriken zur Kampagnenansicht hinzu](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

>[!MORELIKETHIS]
>
>* [Erstellen eines [!DNL ChatGPT Ads] Pixels](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
