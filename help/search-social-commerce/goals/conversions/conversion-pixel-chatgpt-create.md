---
title: '[!DNL ChatGPT Ads] Pixel erstellen'
description: Erfahren Sie, wie Sie ein Pixel für ein [!DNL ChatGPT Ads]-Konto erstellen und seinen Installations-Code kopieren.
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
source-wordcount: '230'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] Pixel erstellen

*Anzeigen in [!DNL ChatGPT] sind eine Pilotfunktion von[!DNL OpenAI]*

Ein [!DNL ChatGPT Ads] Pixel misst die Website-Aktivität für ein [!DNL ChatGPT Ads]-Konto. Nachdem Sie das Pixel erstellt und implementiert haben, können Sie es als Datenquelle für [Konversionsereignisse](conversion-event-chatgpt-create.md) verwenden. Jedes Pixel wird für den ausgewählten Advertiser gespeichert und kann nicht über Advertiser hinweg freigegeben werden.

Bevor Sie beginnen, [verbinden Sie Ihr Werbekonto](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account) mit Search, Social und Commerce. Zum Erstellen eines Pixels ist die Berechtigung zum Bearbeiten von Konvertierungen erforderlich.

Weitere Informationen zur Funktionsweise der Konversionsmessung in [!DNL ChatGPT Ads] und zur Verbesserung der Messqualität finden Sie in der [[!DNL ChatGPT Ads] Dokumentation zur Konversionsmessung](https://help.openai.com/en/articles/20001409-conversion-measurement).

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Klicken Sie auf die Registerkarte **[!UICONTROL ChatGPT Ads]**.

1. Wählen Sie in der Liste **[!UICONTROL ChatGPT ad account]** das Konto aus.

1. Klicken Sie auf **[!UICONTROL Pixel]** und dann oben rechts auf **[!UICONTROL Create pixel]**.

1. Geben Sie eine **[!UICONTROL Pixel name]** mit 3-30 Zeichen ein.

1. Klicken Sie auf **[!UICONTROL Create pixel]**.

1. Klicken Sie im Dialogfeld **[!UICONTROL Copy Pixel Code]** auf ![Pixelcode kopieren](/help/search-social-commerce/assets/clone-new.png "Pixelcode kopieren ")**[!UICONTROL Copy pixel code]**&#x200B;neben dem Code.

   Um **[!UICONTROL Pixel ID]** separat zu kopieren, klicken Sie auf ![Pixel-ID kopieren](/help/search-social-commerce/assets/clone-new.png "Pixel-ID kopieren ")**[!UICONTROL Copy pixel ID]**&#x200B;neben der ID.

1. Fügen Sie den kopierten Code zu jeder Seite Ihrer Website hinzu, auf der Sie die Aktivität und Konversionen messen möchten. Befolgen Sie die [!DNL OpenAI] [Anweisungen zur Konversionsmessung](https://help.openai.com/en/articles/20001409-conversion-measurement), um das Pixel und die Ereignisse zu implementieren, die Sie verfolgen möchten.

Als Nächstes erstellen [Sie ein Konversionsereignis](conversion-event-chatgpt-create.md), das das Pixel als Datenquelle verwendet.

>[!MORELIKETHIS]
>
>* [Konversionsereignis erstellen [!DNL ChatGPT Ads] &#x200B;](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
