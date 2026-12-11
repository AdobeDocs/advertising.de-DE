---
title: Implementieren von [!DNL Google Ads] erweiterten Konversionen für Leads
description: Erfahren Sie mehr über den Workflow zum Einrichten von [!DNL Google Ads] erweiterten Konversionen für Leads.
feature: Search Campaign Management, Conversions
exl-id: b708c9f2-2962-45d9-8780-4e96ef2ae8f7
TQID: 'https://experienceleague.adobe.com/yFJJ662wcsm2KLzCIpxXo6F8nPsklVItHMTBk1h6wHg'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '430'
ht-degree: 0%
---
# Implementieren von [!DNL Google Ads] erweiterten Konversionen für Leads

Nur *[!DNL Google Ads]Konten*

[[!DNL Google Ads] Erweiterte Konversionen für Leads](https://support.google.com/google-ads/answer/9888656) ermöglichen es Ihnen, Benutzer mithilfe Ihrer First-Party-Konversionsdaten Offline-Konversionen zuzuordnen. Verwenden Sie erweiterte Konversionen für Leads in Umgebungen, in denen keine Klick-IDs verfügbar sind, z. B. um Telefon- oder E-Mail-Verkäufe zu verfolgen, die aus Website-Leads resultieren.

Innerhalb von Search, Social und Commerce können Sie:

* [Zeigen Sie Ihre vorhandenen erweiterten Konversionen für Leads](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md) in [!UICONTROL Goals] > [!UICONTROL Conversions] auf der Registerkarte [!UICONTROL Other Networks] an.

  Search, Social und Commerce synchronisieren Ihre vorhandenen erweiterten Konversionen für Leads täglich um 05:00 Uhr in der Zeitzone des Werbetreibenden.

* Erstellen Sie erweiterte Konversionen für Leads.

* Laden Sie Offline-Konversionsdaten von Erstanbietern hoch, um sie Ihren erweiterten Konversionen für Leads zuzuordnen.

* Nehmen Sie Ihre erweiterten Konversionen für Leads als Metriken in Berichte und als gewichtete Metriken in Ziele zur Optimierung auf.

Um diese Funktion zu verwenden, führen Sie die folgenden Schritte aus. Die Schritte zum Erstellen von Konversionsverfolgungs-Tags und zum Erstellen von Konversionsaktionen können optional rückgängig gemacht werden.

1. Melden Sie sich innerhalb von [!DNL Google Ads] für erweiterte Konversionen für Leads an:

   1. Öffnen Sie die Konvertierungseinstellungen des Kontos.

   1. Select bietet die Option für erweiterte Konversionen für Leads und akzeptiert die Nutzungsbedingungen.

   1. Select, ob ein [!DNL Google]-Tag oder [!DNL Google Tag Manager] zum Erstellen des Konvertierungs-Tags verwendet werden soll.

1. Konfigurieren und implementieren Sie ein Tag zum Tracking der Konversionsaktion.

   Anweisungen finden Sie in der [!DNL Google Ads]-Hilfe zum Erstellen von Tags für erweiterte Konversionen für Leads [mithilfe eines [!DNL Google] Tags](https://support.google.com/google-ads/answer/11021502) oder [mithilfe von [!DNL Google Tag Manager]](https://support.google.com/google-ads/answer/11347292).

1. Erstellen Sie eine Konversionsaktion für die erweiterte Konversion für Leads entweder in [Search, Social und Commerce](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md) oder in [Google-Anzeigen](https://support.google.com/google-ads/answer/12216226).

   Wenn Sie die Konversionsaktion in Search, Social und Commerce erstellen, wählen Sie **[!UICONTROL Create Conversion]** als **[!UICONTROL Setup Method]** und **[!UICONTROL Import conversion]** als **[!UICONTROL Type of conversions]** aus. Sie können Konversionsaktionen für einzelne [!DNL Google Ads] Konten erstellen, nicht auf Manager-Kontoebene.

1. Laden Sie so oft wie nötig First-Party-Daten, einschließlich Hash-E-Mail-Adressen oder Telefonnummern, hoch, um sie der Konversion für ein bestimmtes Konto zuzuordnen. Sie können diesen Schritt entweder in [Search, Social und Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md) oder mit [!DNL Google Data Manager] abschließen.

   * In Search, Social und Commerce können Sie eine Vorlage im Format [!DNL Microsoft Excel] herunterladen, Ihre Konversionsdaten eingeben, die Datei lokal speichern und dann die bearbeitete Datei hochladen. Die Vorlage enthält Spalten, in denen angegeben wird, ob das Einverständnis des Benutzers zum Hochladen von Daten in [!DNL Google] zu Werbezwecken und zu Zwecken der Anzeigenpersonalisierung erteilt wurde.

     Alle hochgeladenen Daten werden in Echtzeit mit [!DNL Google Ads] synchronisiert.

   * Weitere Informationen zum Hochladen von Daten mit [!DNL Google Data Manager] finden Sie unter &quot;[Informationen zum Daten-Manager](https://support.google.com/google-ads/answer/14639041)&quot;.

>[!MORELIKETHIS]
>
>* [Konversionsaktion für eine [!DNL Google Ads] erweiterte Konversion für Leads erstellen](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md)
>* [Offline-Konversionsdaten für erweiterte Konversionen hochladen](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)
