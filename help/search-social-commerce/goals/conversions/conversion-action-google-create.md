---
title: (Neue Benutzeroberfläche) Erstellen einer Konversionsaktion für eine [!DNL Google Ads] erweiterte Konvertierung für Leads
description: Erfahren Sie, wie Sie eine [!DNL Google Ads]-Konversionsaktion für eine erweiterte Konversion für Leads erstellen.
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
source-wordcount: '515'
ht-degree: 0%
---
# (Neue Benutzeroberfläche) Erstellen einer Konversionsaktion für eine [!DNL Google Ads] erweiterte Konvertierung für Leads

*Beta-Funktion*

Nur *[!DNL Google Ads]Konten*

Sie können Konversionsaktionen für [!DNL Google Ads] erweiterte Konversionen für Leads erstellen, die für einzelne [!DNL Google Ads] Konten verfolgt werden sollen, nicht für Konversionen, die auf der Ebene eines Manager-Kontos verfolgt werden.

Nachdem Sie die Konversionsaktion erstellt und ein Konversionsverfolgungs-Tag implementiert haben, können Sie [die Offline-Konversionsdaten, die Ihr Unternehmen erfasst](conversions-upload-offline-enhanced-conversions.md), hochladen und der Konversionsaktion zuordnen.

Für [!DNL Microsoft Advertising] Konten ist kein Support verfügbar.

## Erstellen einer Konversionsaktion

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Klicken Sie auf die Registerkarte **[!UICONTROL Other Networks]**.

1. Klicken Sie über der Datentabelle auf **[!UICONTROL Set up Conversion]**.

1. Geben Sie die Einstellungen für die [Konversionsaktion](#conversion-action-settings-google) an.

   1. Select die [!UICONTROL Setup Method] *[!UICONTROL Create Conversion]*.

   1. Select erstellt das Konto und wählt dann den Konversionstyp aus: *[!UICONTROL Import conversion]*.

   1. Klicken Sie auf **[!UICONTROL Next]**.

   1. Geben Sie die Optionen für die Konvertierungsaktion an.

   1. Klicken Sie auf **[!UICONTROL Review and Save]**, um die Einstellungen zu überprüfen.

   1. Klicken Sie auf **[!UICONTROL Generate]**.

1. Lesen Sie die Informationen zum Erstellen eines Tracking-Tags für die erweiterte Konversion für Leads, und klicken Sie dann auf **[!UICONTROL Next]**.

   Sie müssen das Konversions-Tag erstellen und es nach Bedarf auf den Websites implementieren, von denen aus Sie die Konversionsmetrik verfolgen möchten. Außerdem müssen Sie erweiterte Konversionen für Leads aktivieren und den Nutzungsbedingungen für Kundendaten zustimmen. Anweisungen finden Sie in den [!DNL Google Ads] Anweisungen zum &quot;[Konfigurieren des  [!DNL Google] Tags für erweiterte Konversionen für Leads](https://support.google.com/google-ads/answer/11021502)&quot;.

   Wenn Sie transaktionsspezifische Konversionswerte verfolgen möchten, [passen Sie Ihr Ereignis-Snippet an](https://support.google.com/google-ads/answer/6095947).

1. Klicken Sie auf **[!UICONTROL Close].**

## Einstellungen für Konversionsaktionen {#conversion-action-settings-google}

### Abschnitt „Einrichtungspfad“

**[!UICONTROL Setup Method]:** Der Aktionstyp: *[!UICONTROL Create Conversion]*

**[!UICONTROL Platform]:** Das Anzeigennetzwerk: *[!UICONTROL Google]*.

### Abschnitt „Konversionsdetails“

**[!UICONTROL Select Account]:** Das entsprechende [!DNL Google Ads]-Konto.

**[!UICONTROL Type of conversions]:** Der Typ der zu verfolgenden Konversion: Select *[!UICONTROL Import conversion]*. Alle anderen Typen werden verwendet, um Konversionsverfolgungstags (keine Konversionsaktionen) für andere Konversionstypen zu erstellen.

### Abschnitt Konvertierungseinstellungen

**[!UICONTROL Conversion Name]:** Ein eindeutiger Name für die Konvertierungsaktion.

**[!UICONTROL Goal Category]:** Die Konversionskategorie, z. B. *Qualifizierter Lead* oder *Registrieren*.

**[!UICONTROL Preferred Action optimization]:** Ob das Ziel ein *[!UICONTROL Primary action used for bidding optimization]* oder ein *[!UICONTROL Secondary action not used for bidding optimization]* ist.

**[!UICONTROL Conversion Value]:** Messen des [Werts jeder Konversion](https://support.google.com/google-ads/answer/13064207):

* *[!UICONTROL Use the same value for each conversion],*. Dies erfordert, dass Sie eine Währung auswählen und den Wert für jede Konvertierung eingeben.

* *[!UICONTROL Use different values for each conversion],*. Dies erfordert, dass Sie eine Währung auswählen und für jede Konvertierung einen Standardwert eingeben. Sie können den Standardwert im -Tag in einen transaktionsspezifischen Wert ändern, wenn Sie das Tag auf einer bestimmten Web-Seite implementieren.

* *[!UICONTROL Don't use a value for this conversion action (Not recommended)]*

**[!UICONTROL Count]:** [Anzahl der zu zählenden Konversionen pro Klick oder Interaktion](https://support.google.com/google-ads/answer/3438531): *[!UICONTROL Every (Recommended for every purchases because every purchase is valuable)]* oder *[!UICONTROL One (Recommended for leads, sign-ups and other conversions for which only the first interaction is valuable)]*.

**[!UICONTROL Click-Through Conversion Window]:** Die maximale Anzahl von Tagen nach einer Anzeigeninteraktion, für die Konversionen aufgezeichnet werden. Für Kampagnen zum Suchen, Anzeigen und Einkaufen kann das Fenster 1 bis 90 Tage lang sein. Select eine Zahl eingeben oder **[!UICONTROL Custom]** auswählen und eine Zahl eingeben.

**[!UICONTROL View-Through Conversion Window]:** Die maximale Anzahl von Tagen, nachdem ein Benutzer Ihre Anzeigen angesehen hat, für die View-Through-Konversionen aufgezeichnet werden. Für Kampagnen zum Suchen, Anzeigen und Einkaufen kann das Fenster 1 bis 90 Tage lang sein. Select eine Zahl eingeben oder **[!UICONTROL Custom]** auswählen und eine Zahl eingeben.

**[!UICONTROL Attribution Model]:** [Das Attributionsmodell, das bestimmt, wie viel Credits jede Anzeigeninteraktion erhält](https://support.google.com/google-ads/answer/6259715?sjid=8211249329930775138): *[!UICONTROL Data driven]* oder *[!UICONTROL Last click]*.

>[!MORELIKETHIS]
>
>* [(Neue Benutzeroberfläche) Hochladen von Offline-Konversionsdaten für erweiterte Konversionen](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/upload-data-offline-conversions.md)
>* [Offline-Konversionsdaten für erweiterte Konversionen hochladen](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/upload-data-offline-conversions.md)
>* [Erweiterte Konversionen für Leads implementieren [!DNL Google Ads] 2](/help/search-social-commerce/legacy-ui/campaign-management/special-workflows/google-enhanced-conversions-leads.md)
