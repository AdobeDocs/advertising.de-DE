---
title: (Neue Benutzeroberfläche) Hochladen von Offline-Konversionsdaten für erweiterte Konversionen
description: Erfahren Sie, wie Sie Erstanbieter- und Offline-Konversionsdaten für die Zuordnung zu [!DNL Google Ads] erweiterten Konversionen für Leads und [!DNL Microsoft Advertising] erweiterten Konversionen hochladen.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: ce98c00a0d1f754481ab653cdb8f133c5cd575cd
workflow-type: tm+mt
source-wordcount: '908'
ht-degree: 0%
---
# Hochladen von Offline-Konversionsdaten für erweiterte Konversionen

Nur *[!DNL Google Ads]- und [!DNL Microsoft Advertising]-Konten*

Sie können Ihre Erstanbieter-Offline-Konversionsdaten - einschließlich gehashter E-Mail-Adressen und Telefonnummern - hochladen, um sie Ihren vorhandenen [[!DNL Google Ads] erweiterten Konversionen für Leads](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/conversion-action-google.md) und [[!DNL Microsoft Advertising] erweiterten Konversionen](https://help.ads.microsoft.com/#apex/ads/en/60178) zuzuordnen. Alle hochgeladenen Daten werden in Echtzeit mit dem Werbenetzwerk synchronisiert.

## (Neue Benutzeroberfläche) Hochladen von Daten für erweiterte Konversionen

*Beta-Funktion*

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Other Networks]**.

1. Klicken Sie über der Datentabelle auf **[!UICONTROL Set up Conversion]**.

1. Geben Sie die Einstellungen für den Datenupload an:

   1. Auf der Registerkarte [!UICONTROL Basic Details]:

      1. Select die [!UICONTROL Setup Method] *[!UICONTROL Data Upload]*.

      1. Select die [!UICONTROL Platform]: *[!UICONTROL Google]* oder *[!UICONTROL Microsoft]*.

      1. Klicken Sie auf **[!UICONTROL Next]**.

   1. Auf der Registerkarte [!UICONTROL Configure]:

      1. (Optional) Um eine Vorlage mit allen [&#x200B; erforderlichen Datenfeldern](#enhanced-conversions-leads-data) im Format [!DNL Microsoft Excel] herunterzuladen, klicken Sie auf **[!UICONTROL Download Template]** und laden Sie dann die Datei gemäß dem normalen Verfahren Ihres Browsers herunter.

         Sie können die Datei bearbeiten, um Ihre Daten einzubeziehen und Ihre Änderungen zu speichern, und die Datei dann in das angegebene Anzeigennetzwerkkonto hochladen.

      1. Select : Das Netzwerkkonto, in das die Daten hochgeladen werden.

      1. Führen Sie im Feld [!UICONTROL Upload Conversion File] einen der folgenden Schritte aus:

         * Ziehen Sie eine Datei in das Feld.

         * Klicken Sie auf **[!UICONTROL Browse File]** und wählen Sie dann eine Datei aus, die von Ihrem Gerät oder Netzwerk hochgeladen werden soll.

   1. Klicken Sie auf **[!UICONTROL Review and Save]**, um die Einstellungen zu überprüfen.

   1. Klicken Sie auf **[!UICONTROL Upload]**.

## (Alte Benutzeroberfläche) Hochladen von Daten für erweiterte Konversionen

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Search, Social, & Commerce]> [!UICONTROL Admin] >[!UICONTROL Conversions]** und dann auf die Registerkarte **[!UICONTROL Upload]**.

1. Select das Werbenetzwerk und dann das Konto.

1. (Optional) Um eine Vorlage mit allen [&#x200B; erforderlichen Datenfeldern](#enhanced-conversions-leads-data) im Format [!DNL Microsoft Excel] herunterzuladen, klicken Sie auf **[!UICONTROL View Template]** und laden Sie dann die Datei gemäß dem normalen Verfahren Ihres Browsers herunter.

   Sie können die Datei bearbeiten, um Ihre Daten einzubeziehen und Ihre Änderungen zu speichern, und die Datei dann im nächsten Schritt hochladen.

1. Klicken Sie auf **[!UICONTROL Choose File]** und wählen Sie dann eine Datei aus, die von Ihrem Gerät oder Netzwerk hochgeladen werden soll.

## Erforderliche Daten für hochgeladene Dateien {#enhanced-conversions-leads-data}

### Daten über der Tabelle

`Parameters:TimeZone=insert_timezone`

Geben Sie die Zeitzone des Kontos entweder an diesem Speicherort oder in der Spalte &quot;[!UICONTROL Conversion Time]&quot; für jede Zeile ein. Verwenden Sie entweder a\) ([!DNL [!DNL Google Ads] only]) das [unterstützte Zeitzonen-ID-Format](https://developers.google.com/google-ads/api/data/codes-formats#timezone_ids) oder b\) den GMT-Offset, angegeben durch + oder - und die 4-stellige Zeitdifferenz (z. B. -0500 für New York, +0100 für Berlin oder +0000 für Greenwich Mean Time).

### Tabellenspalten und Werte für [!DNL Google Ads]

| Spalte | Beschreibung |
| ------ | ----------- |
| [!UICONTROL Email] | Die E-Mail-Adresse des Benutzers, die mit dem SHA-256-Algorithmus gehasht werden muss. Jede Zeile muss entweder einen [!UICONTROL Email]-Wert oder einen [!UICONTROL Phone Number]-Wert enthalten. |
| [!UICONTROL Phone Number] | Die Telefonnummer des Benutzers, die mit dem SHA-256-Algorithmus gehasht werden muss. Sie muss einen Ländercode enthalten und darf Bindestriche und andere Symbole enthalten. Jede Zeile muss entweder einen [!UICONTROL Email]-Wert oder einen [!UICONTROL Phone Number]-Wert enthalten. |
| [!UICONTROL Conversion Name] | (Erforderlich) Der Name der Konvertierungsaktion. |
| [!UICONTROL Conversion Time] | (Erforderlich) Der Zeitpunkt, zu dem das Konversionsereignis in einem [unterstützten Zeitformat](https://support.google.com/google-ads/answer/7014069#prepare_data) aufgetreten ist. Wenn Sie die Zeitzonen-ID des Kontos nicht in die Zeile `Parameters:TimeZone=insert_timezone` über der Datentabelle aufnehmen, schließen Sie die Zeitzone für jede Zeile entweder mit a\) dem [unterstützten Zeitzonen-ID-Format](https://developers.google.com/google-ads/api/data/codes-formats#timezone_ids) oder b\) dem GMT-Offset, wie durch + oder angegeben, und der 4-stelligen Zeitdifferenz (z. B. -0500 für New York, +0100 für Berlin oder +0000 für Greenwich Mean Time) ein. |
| [!UICONTROL Conversion Value] | (Erforderlich) Der numerische Konvertierungswert. |
| [!UICONTROL Conversion Currency] | Der Währungscode für das Konversionsereignis. |
| [!UICONTROL Ad User Data] | (Gilt für Daten von Benutzern im Europäischen Wirtschaftsraum (EWR) oder im Vereinigten Königreich (UK)) Gibt an, ob die Benutzerzustimmung für den Versand von Benutzerdaten an [!DNL Google] zu Zwecken der Anzeigenpersonalisierung erteilt wurde. Werte können `Granted`, `Denied` oder \[null\] enthalten (der als `Unspecified` an [!DNL Google Ads] gesendet wird). **Hinweis:** [!DNL Google Ads] erzwingt derzeit kein Einverständnis für erweiterte Konversionen für Leads, kann dies aber in Zukunft tun. |
| [!UICONTROL Ad Personalization] | (Gilt für Daten, die sich auf Benutzer im Europäischen Wirtschaftsraum (EWR) oder im Vereinigten Königreich (UK) beziehen) Gibt an, ob die Benutzerzustimmung für den Versand von Benutzerdaten an [!DNL Google] zu Werbezwecken erteilt wurde. Werte können `Granted`, `Denied` oder \[null\] enthalten (der als `Unspecified` an [!DNL Google Ads] gesendet wird). **Hinweis:** [!DNL Google Ads] erzwingt derzeit kein Einverständnis für erweiterte Konversionen für Leads, kann dies aber in Zukunft tun. |

### Tabellenspalten und Werte für [!DNL Microsoft Advertising]

Weitere Anweisungen zum Formatieren und Hashen der Daten finden Sie in der [!DNL Microsoft Ads]-Dokumentation zu [erweiterten Konvertierungen](https://help.ads.microsoft.com/#apex/ads/60178).

| Spalte | Beschreibung |
| ------ | ----------- |
| [!UICONTROL Email] | Die E-Mail-Adresse des Benutzers, die mit dem SHA-256-Algorithmus gehasht werden muss. Jede Zeile muss entweder einen [!UICONTROL Email]-Wert oder einen [!UICONTROL Phone Number]-Wert enthalten. |
| [!UICONTROL Phone Number] | Die Telefonnummer des Benutzers, die mit dem SHA-256-Algorithmus gehasht werden muss. Sie muss einen Ländercode enthalten und darf Bindestriche und andere Symbole enthalten. Bei erweiterten Offline-Konvertierungen muss jede Zeile entweder einen [!UICONTROL Email]-Wert oder einen [!UICONTROL Phone Number]-Wert enthalten. |
| [!UICONTROL Conversion Name] | (Erforderlich) Der Name der Konvertierungsaktion. |
| [!UICONTROL Conversion Time] | (Erforderlich) Der Zeitpunkt, zu dem das Konversionsereignis aufgetreten ist. Wenn Sie die Zeitzonen-ID des Kontos nicht in der Zeile `Parameters:TimeZone=insert_timezone` über der Datentabelle angeben, geben Sie für jede Zeile die Zeitzone mit dem GMT-Offset an, wie durch + oder - angegeben, und die 4-stellige Zeitdifferenz (z. B. -0500 für New York, +0100 für Berlin oder +0000 für Greenwich Mean Time). Eine Liste der Zeitzonen für verschiedene Städte finden Sie unter [https://learn.microsoft.com/en-us/advertising/guides/time-zones](https://learn.microsoft.com/en-us/advertising/guides/time-zones). Achten Sie jedoch darauf, dass Sie das hier angegebene Format anstelle des Formats in der Zeitzonenliste verwenden. |
| [!UICONTROL Conversion Value] | (Erforderlich) Der numerische Konvertierungswert. |
| [!UICONTROL Conversion Currency] | Der Währungscode für das Konversionsereignis. |

>[!MORELIKETHIS]
>
>* [Erweiterte Konversionen für Leads implementieren [!DNL Google Ads] 2](/help/search-social-commerce/legacy-ui/campaign-management/special-workflows/google-enhanced-conversions-leads.md)
>* [Implementieren [!DNL Microsoft Advertising] erweiterter Offline-Konversionen](/help/search-social-commerce/legacy-ui/campaign-management/special-workflows/microsoft-enhanced-conversions.md)
>* [Konversionsaktion für eine [!DNL Google Ads] erweiterte Konversion für Leads erstellen](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/conversion-action-google.md)
>* [Konversionsmetriken für Suche, Social Media und Commerce hochladen nach [!DNL Google Ads]](/help/search-social-commerce/legacy-ui/tools/conversion-metrics-upload-to-google.md)
