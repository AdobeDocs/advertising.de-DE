---
title: Implementieren von [!DNL Microsoft Advertising] erweiterten Konversionen für Offline-Konversionen
description: Erfahren Sie mehr über den Workflow zum Einrichten von [!DNL Microsoft Advertising] erweiterten Konversionen für Offline-Konversionen.
feature: Search Campaign Management, Conversions
exl-id: 44937db7-9e80-4a5d-85c7-5bd5febc3b96
TQID: 'https://experienceleague.adobe.com/GLFczqDqV8HE5hUZt8ORAlQMNy4OqQTtMdaHoYoN10U'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '281'
ht-degree: 0%
---
# Implementieren von [!DNL Microsoft Advertising] erweiterten Konversionen für Offline-Konversionen

Nur *[!DNL Microsoft Advertising]Konten*

[[!DNL Microsoft Advertising] Erweiterte Konversionen](https://help.ads.microsoft.com/#apex/ads/en/60178) ermöglichen es Ihnen, Benutzer mithilfe Ihrer First-Party-Konversionsdaten Offline-Konversionen zuzuordnen. Verwenden Sie erweiterte Konversionen in Umgebungen, in denen keine Klick-IDs verfügbar sind, z. B. zum Nachverfolgen von Telefon- oder E-Mail-Verkäufen, die aus Website-Leads resultieren.

Innerhalb von Search, Social und Commerce können Sie:

* [Vorhandene erweiterte Konversionen für Offline-Konversionen anzeigen](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md) in [!UICONTROL Goals] > [!UICONTROL Conversions] auf der Registerkarte [!UICONTROL Other Networks].

  Search, Social und Commerce synchronisieren Ihre vorhandenen erweiterten Konversionen täglich um 05:00 Uhr in der Zeitzone des Werbetreibenden.

* Laden Sie Offline-Konversionsdaten von Erstanbietern hoch, um sie Ihren vorhandenen erweiterten Konversionszielen zuzuordnen.

* Nehmen Sie Ihre erweiterten Konversionen als Metriken in Berichte und als gewichtete Metriken in Ziele zur Optimierung auf.

Um diese Funktion zu verwenden, führen Sie die folgenden Schritte aus.

1. Befolgen Sie alle Voraussetzungen in der [!DNL Microsoft Advertising]-Hilfe zu &quot;[erweiterten Konversionen](https://help.ads.microsoft.com/#apex/ads/en/60178)&quot;.

1. [Richten Sie in [!DNL Microsoft Advertising]](https://help.ads.microsoft.com/#apex/ads/en/60178) ein erweitertes Konversionsziel ein.

1. Laden Sie so oft wie nötig First-Party-Daten, einschließlich Hash-E-Mail-Adressen oder Telefonnummern, hoch, um sie der Konversion für ein bestimmtes Konto zuzuordnen. Sie können diesen Schritt in [Search, Social und Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md) oder in [!DNL Microsoft Advertising] ausführen.

   * In Search, Social und Commerce können Sie eine Vorlage im Format [!DNL Microsoft Excel] herunterladen, Ihre Konversionsdaten eingeben, die Datei lokal speichern und dann die bearbeitete Datei hochladen.

     Alle hochgeladenen Daten werden in Echtzeit mit [!DNL Microsoft Advertising] synchronisiert.

   * Weitere Informationen zum Hochladen von Daten in [!DNL Microsoft Advertising] finden Sie im Abschnitt „Einrichten erweiterter Konversionen für Offline-Konversionen“ in der [!DNL Microsoft Advertising]-Hilfe zu &quot;[erweiterten Konversionen](https://help.ads.microsoft.com/#apex/ads/en/60178)&quot;.

>[!MORELIKETHIS]
>
>* [Offline-Konversionsdaten für erweiterte Konversionen hochladen](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)
