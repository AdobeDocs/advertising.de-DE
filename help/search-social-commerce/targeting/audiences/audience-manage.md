---
title: Verwalten von Audiences
description: Erfahren Sie mehr über die Zielgruppenbibliothek und darüber, wie Sie unterstützte Zielgruppen für [!DNL Google Ads], [!DNL Microsoft Advertising] und [!DNL ChatGPT Ads] verwalten.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '928'
ht-degree: 0%
---
# Verwalten von Audiences

Nur *[!DNL Google Ads]-, [!DNL Microsoft Advertising]- und [!DNL ChatGPT Ads]-Konten*

Eine Zielgruppe ist eine Benutzergruppe, die Sie als [Ziel](audience-targets-manage.md) oder [Ausschluss](audience-exclusions.md) für unterstützte Kampagnen und Anzeigengruppen im selben Werbenetzwerk verwenden können. Das Anzeigennetzwerk bestimmt, wie groß eine Zielgruppe sein muss, um anvisiert zu werden.

Wählen Sie für [!DNL ChatGPT Ads] die Zielgruppen aus, die in die [Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md) ein- oder ausgeschlossen werden sollen, und nicht in den [!UICONTROL Targets]- und [!UICONTROL Exclusions]-Ansichten.

## Über die Ansicht [!UICONTROL Library] {#audience-view-about}

Die Ansicht [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library] listet die Zielgruppen für den ausgewählten Advertiser auf.

### Zielgruppen nach Netzwerk

Im Menü **[!UICONTROL Network]** können Sie auswählen, welche Zielgruppen angezeigt werden sollen:

* **[!UICONTROL All Other Network]:** [!DNL Google Ads] und [!DNL Microsoft Advertising] Zielgruppen, einschließlich:

  * **[!DNL Google Ads]:** Kundendatenbasierte, marktinterne und ähnliche Zielgruppen.

  * **[!DNL Microsoft Advertising]:** Remarketing, dynamisches Remarketing, benutzerdefiniert, Kundenabstimmung, marktinterne und ähnliche Zielgruppen.

* **[!UICONTROL ChatGPT Ads]:** Kundenlisten-Zielgruppen, die zu einzelnen [!DNL ChatGPT Ads] Konten gehören.

### Erforderliche Berechtigungen

* **[!UICONTROL View Audiences]:** Anzeigen von Zielgruppendaten.

* **[!UICONTROL Edit Audience Library]:** Erstellen Sie Zielgruppen, wählen Sie Zeilen aus und löschen Sie unterstützte Zielgruppen.

### Verfügbare Aktionen

* [Erstellen einer  [!DNL ChatGPT Ads] benutzerdefinierten Zielgruppe aus einer Kundenliste](#audience-chatgpt-create)

<!--
Restricted to internal beta users:

* [Create a customer match audience from a customer data list](#audience-customer-list-create)

* [Create a Google Ads audience from Adobe audiences](#audience-adobe-create)

* [Create a Microsoft Advertising dynamic remarketing audience](#audience-dynamic-create)

* [Update a customer match audience using a customer data list](#audience-customer-list-edit)

* [Edit a dynamic remarketing audience](#audience-dynamic-edit)
-->

* [Löschen einer dynamischen Remarketing-Zielgruppe](#audience-delete)

* [Alle Daten in ausgewählten Zeilen in die Zwischenablage kopieren](#copy-to-clipboard)

## Zielgruppen-Datenquellen {#audience-data-sources}

Sie können Audiences verwenden, die auf den folgenden Datenquellen basieren:

* **Adobe-Zielgruppensegmente:** Werbetreibende mit angemeldeten Adobe Audience Manager- oder Adobe Analytics-Konten können [!DNL Google Ads] Zielgruppen für den Kundenabgleich basierend auf ihren bestehenden [!DNL Adobe] Segmenten verwenden.

  * Für Werbetreibende mit [!DNL Analytics] Konten, die nicht auch über Audience Manager verfügen, verwenden die Zielgruppen Benutzer-IDs aus [!DNL Analytics] Segmenten, die mit Adobe CX Enterprise freigegeben wurden.

  * Für Werbetreibende mit Audience Manager-Konten verwenden die Zielgruppen Benutzer-IDs aus Audience Manager-Segmenten, die Search, Social und Commerce als Ziel haben. Dazu können [!DNL Analytics] in Adobe CX Enterprise veröffentlichte Segmente und Segmente gehören, die mit der Adobe CX Enterprise-Zielgruppenbibliothek erstellt wurden.

  Das [!DNL Google Ads]-Konto muss [&#x200B; für den Kundenabgleich](https://support.google.com/adspolicy/answer/6299717) geeignet sein und für [&#x200B; Benutzer-ID-Segmente](https://support.google.com/google-ads/answer/9199250) angemeldet sein. Das Advertiser-Konto in Search, Social und Commerce muss ebenfalls so konfiguriert sein, dass Zielgruppen für den Kundenabgleich erstellt werden können. Wenden Sie sich an Ihr Adobe-Accountteam , um die Funktion zu aktivieren.

  [!DNL Adobe] Segmentdaten und Cookie-Synchronisierungsdateien für kundendatenbasierte Zielgruppen werden täglich mit [!DNL Google Ads] synchronisiert.

* **Adobe Campaign-E-Mail-Listen:** Ihr Adobe-Account-Team kann Sie beim Einrichten eines Workflows unterstützen, um eine Zielgruppe für den [!DNL Google Ads]-Kundenabgleich aus einer E-Mail-Liste in [!DNL Campaign] zu erstellen und zu aktualisieren. Der Workflow wird in [!DNL Campaign] konfiguriert, nicht in der Zielgruppenbibliothek. Siehe &quot;[Erstellen einer Zielgruppe für den Kundenabgleich über eine Adobe Campaign-E-Mail-Liste](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md)&quot;.

* **Kundendatenlisten:** Werbetreibende mit berechtigten [!DNL Google Ads]- oder [!DNL Microsoft Advertising]-Konten können Zielgruppen für den Kundenabgleich verwenden, die auf CSV-Dateien basieren, welche primäre Kennungen aus ihren CRM-Systemen (Customer Relationship Management) enthalten. [!DNL ChatGPT Ads] Konten unterstützen [benutzerdefinierte Zielgruppen, die aus CSV- oder TXT-Kundenlisten erstellt wurden](#audience-chatgpt-create).

* **Dynamische Remarketing-Listen:** Werbetreibende mit [!DNL Microsoft Advertising] Konten können Zielgruppen verwenden, die auf Benutzenden basieren, die kürzlich mit ihren Produkten interagiert haben, z. B. Produkt-Viewer oder frühere Käufer. Für diese Zielgruppen ist das JavaScript-Konversions- und Zielgruppen-Tracking-Tag des Werbenetzwerks auf den entsprechenden Web-Seiten erforderlich.

  Dynamische Remarketing-Zielgruppen können mit Shopping-Kampagnen in den Such- und Zielgruppennetzwerken verwendet werden, um Benutzende mit Produktanzeigen erneut anzusprechen, und mit Suchkampagnen, um Benutzende mit Textanzeigen und dynamischen Suchanzeigen erneut anzusprechen.

  >[!NOTE]
  >
  >Angebotsmodifikatoren für dynamische Remarketing-Audience-Ziele werden in Portfolios mit der Einstellung [!UICONTROL Auto-optimize Bid Adjustment Values] nicht optimiert.

>[!NOTE]
>
>Für [!DNL Google Ads] und [!DNL Microsoft Advertising] Zielgruppen speichert Search, Social und Commerce keine Kundendaten, die Sie hochladen, oder Kundendaten aus [!DNL Adobe] Segmenten, die zum Erstellen oder Bearbeiten einer Zielgruppe verwendet werden.

## Erstellen einer benutzerdefinierten Zielgruppe [!DNL ChatGPT Ads] aus einer Kundenliste {#audience-chatgpt-create}

*Anzeigen in [!DNL ChatGPT] sind eine Pilotfunktion von[!DNL OpenAI]*

Erstellen Sie eine benutzerdefinierte Zielgruppe aus einer Kundenliste, um Personen in Ihren [!DNL ChatGPT Ads] Kampagnen anzusprechen oder auszuschließen. Zum Erstellen einer Zielgruppe ist die Berechtigung [!UICONTROL Edit Audience Library] erforderlich.

Eine Zielgruppe [!DNL ChatGPT Ads] kann nach ihrer Erstellung nicht mehr bearbeitet werden. Um eine andere Kundenliste zu verwenden, erstellen Sie eine neue Audience und aktualisieren Sie die [Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md).

### Zielgruppendatei vorbereiten

Verwenden Sie eine CSV- oder TXT-Datei mit bis zu 500 MB. Zu den unterstützten Kennungen gehören unformatierte oder SHA-256-gehashte E-Mail-Adressen und Telefonnummern sowie unformatierte Android Advertising IDs (GAIDs).

* **CSV:** Enthält Kopfzeilen, die die Daten in jeder Spalte identifizieren. Unterstützte Kopfzeilen sind `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` und `gaid`.

* **TXT:** Enthält eine Kennung pro Zeile ohne Kopfzeile. Sie wählen den Kennungstyp aus, wenn Sie die Datei hochladen.

### Hochladen der Liste und Erstellen der Audience

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Library]**.

1. Select **[!UICONTROL ChatGPT Ads]** aus dem Menü **[!UICONTROL Network]**.

1. Klicken Sie auf **[!UICONTROL Create Audience]**.

1. Wählen Sie in **[!UICONTROL Basic Settings]** [!DNL ChatGPT Ads] und das Konto aus.

1. Geben Sie in **[!UICONTROL Audience Details]** eine **[!UICONTROL Audience Name]** und eine optionale **[!UICONTROL Description]** ein.

1. Lesen Sie die verknüpften [!DNL Adobe] und [!DNL ChatGPT] Datenschutzrichtlinien, und aktivieren Sie dann das Kontrollkästchen, um anzugeben, dass Sie deren Bedingungen zustimmen.

1. Wählen Sie für **[!UICONTROL Audience file]** die Datei auf Ihrem Gerät oder im Netzwerk aus.

1. (Nur TXT-Dateien) Select die **[!UICONTROL Identifier type]**: *[!UICONTROL Email]*, *[!UICONTROL Phone]*, *[!UICONTROL Android advertising ID (GAID)]*, *[!UICONTROL Hashed Email (SHA-256)]* oder *[!UICONTROL Hashed Phone (SHA-256)]*.

1. Klicken Sie auf **[!UICONTROL Upload File]** und warten Sie, bis der Upload abgeschlossen ist.

1. Klicken Sie auf **[!UICONTROL Review and Save]**.

1. Überprüfen Sie die Einstellungen. Um eine Einstellung zu ändern, klicken Sie im entsprechenden Abschnitt auf **[!UICONTROL Edit]**.

1. Klicken Sie auf **[!UICONTROL Create]**.

Die Verarbeitung kann einige Zeit in Anspruch nehmen. Klicken Sie in der Ansicht [!UICONTROL Library] auf **[!UICONTROL Refresh]**, um die Zielgruppendaten zu aktualisieren.

Wählen Sie nach der Verarbeitung die Audience in **[!UICONTROL Include audience]** oder **[!UICONTROL Exclude audience]** in den [Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md). Die Zielgruppe muss zum selben Konto wie die Kampagne gehören und die Eignungskriterien für die Ein- oder Ausschließung erfüllen.

<!--
Restricted to internal beta users: audience creation and library editing.

## Create a customer match audience from a customer data list {#audience-customer-list-create}

*[!DNL Google Ads] and [!DNL Microsoft Advertising] accounts that are eligible for customer match only*

For [!DNL Microsoft Advertising], the file can include email addresses. For [!DNL Google Ads], the file can include email addresses, mailing addresses, telephone numbers, user IDs, or mobile device IDs.

Creating and editing library audiences requires the [!UICONTROL Edit Audience Library] permission in addition to internal beta access.

1. Prepare a CSV file with the customer data in the required format.

   First and last names, email addresses, and telephone numbers must be hashed using SHA-256. Follow the network's formatting requirements for the selected identifier type. See the [Google Ads formatting guidelines](https://support.google.com/google-ads/answer/7476159) or the [Microsoft Advertising instructions for preparing customer match lists](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select the ad network and account.

1. In **[!UICONTROL Data Source]**, select the customer-list option.

1. Enter the **[!UICONTROL Audience Name]** and select the **[!UICONTROL Data Upload Type]**:

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]**, or **[!UICONTROL Mobile Device IDs]**.

     User ID lists are available only to eligible [!DNL Google Ads] advertisers in the U.S. who are opted in for user ID segments.

1. (Mobile device ID lists only) Select the **[!UICONTROL OS Type]** and enter the **[!UICONTROL App ID]**.

   For an Android app, use its package name in [!DNL Google Play], such as `com.example.game` from `https://play.google.com/store/apps/details?id=com.example.game`. For an iOS app, use its application ID from the [!DNL App Store], such as `id284882215`. Your development team can provide the ID.

1. In **[!UICONTROL Select File]**, select the CSV file from your device or network.

1. Select the check box to indicate that you agree with the [!DNL Adobe] and ad network privacy policies.

1. ([!DNL Google Ads]; optional) If you do business in the European Economic Area (EEA) or United Kingdom (UK) and have collected all required user consents, select the consent check box to send the consent status as **[!UICONTROL GRANTED]** for advertising and ad personalization.

   If you leave the check box unselected, the consent status is sent as **[!UICONTROL UNSPECIFIED]**. [!DNL Google Ads] ignores data for EEA and UK users with an unspecified consent status, which can cause data discrepancies and performance issues.

1. Click **[!UICONTROL Upload File]** and wait for the upload to finish.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available.

   Membership days specify how long a user's cookie stays in the audience. Use the length of time for which you expect the ad to remain relevant. Customer lists don't expire unless you enter a value.

1. Click **[!UICONTROL Review and Save]**.

1. Review the settings. To change a setting, click **[!UICONTROL Edit]** in the applicable section.

1. Click **[!UICONTROL Create]**.

The ad network may take up to 24 hours to process the file. See the [Google Ads documentation on customer match and its limitations](https://support.google.com/displayvideo/answer/9539301).

## Create Google Ads customer match audiences from Adobe audiences {#audience-adobe-create}

*Advertisers with an Adobe Advertising-Adobe Audience Manager or Adobe Advertising-Adobe Analytics integration only*

Each [!DNL Adobe] audience can be used for only one [!DNL Google Ads] audience. Each new audience has the same name as the original [!DNL Adobe] audience.

1. Complete the prerequisites:

   1. Ask an [!DNL Adobe] administrator or account manager to enable customer match audiences for the advertiser.

   1. Implement the [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=de){target="_blank"} version 2.0 or higher.

   1. Deploy the following tag as high as possible on the advertiser's webpages from which the audience should be tracked:

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      Replace `Advertising_Cloud_UserID` with the advertiser's unique numeric user ID.

   1. Have an authorized user [configure synchronization with the advertiser's organization account in Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md).

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu, and then click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select [!DNL Google Ads] and the account.

1. In **[!UICONTROL Data Source]**, select the Adobe audience option.

1. In **[!UICONTROL Adobe Audience]**, select one or more available segments. You can search the list.

   Segments already used for another [!DNL Google Ads] audience aren't available. If you select multiple segments, a separate audience is created for each segment.

1. Select the available customer list user ID option in **[!UICONTROL Audience Type]**.

1. Select the check box to indicate that you agree with the [!DNL Adobe] and ad network privacy policies.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available.

   Remarketing lists have a maximum duration of 540 days. Customer lists don't have a maximum duration; enter 10000 to indicate that the cookie never expires.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Create]**.

Search, Social, & Commerce automatically pushes a [!DNL Google] tracking URL back to each source segment so that [!DNL Google] can track the audience. [!DNL Google] may take up to 24 hours to process the audience.

>[!TIP]
>
>For real-time segmentation, use Audience Manager-created audiences. [!DNL Analytics] segments synced to Adobe CX Enterprise may have smaller populations because they're synced daily. Users who qualify for a segment may not be included until the next day.

## Create a Microsoft Advertising dynamic remarketing audience {#audience-dynamic-create}

You can create multiple dynamic remarketing audiences using the same tracking tag.

1. Implement the [Microsoft Advertising universal event tracking (UET) tag with the required product ID and page type parameters](https://help.ads.microsoft.com/#apex/ads/en/56910/1/#exp85) on the relevant webpages. Identify the tag's name.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu, and then click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select [!DNL Microsoft Advertising] and the account.

1. In **[!UICONTROL Data Source]**, select the dynamic remarketing list option.

1. Enter the **[!UICONTROL Audience Name]**.

1. In **[!UICONTROL Tag Name]**, select the UET tag on the webpages whose users comprise the audience.

1. In **[!UICONTROL Whom to add to your audience]**, select **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]**, or **[!UICONTROL Shopping Cart Abandoners]**.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available. For dynamic remarketing audiences, membership can range from 1-180 days.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Create]**.

Dynamic remarketing audiences are eligible for targeting once they include at least 300 users.

## Update a customer match audience using a customer data list {#audience-customer-list-edit}

You can update customer match audiences created from data files, but not [!DNL Google Ads] audiences created from [!DNL Adobe] audiences. You can add or delete members, or replace all existing members. You can't edit multiple library audiences at once.

1. Prepare a CSV file in the required format, using the same data type as the original list. For mobile device IDs, use the same app and operating system.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Select the check box next to one audience, and then click **[!UICONTROL Edit]** in the bulk actions toolbar.

1. In **[!UICONTROL Select Action]**, select:

   * **[!UICONTROL Add]:** Add members from the uploaded file who aren't already in the audience.

   * **[!UICONTROL Delete]:** Remove members in the uploaded file from the audience.

   * **[!UICONTROL Replace]:** Replace all existing audience members with the uploaded data.

1. In **[!UICONTROL Select File]**, select the CSV file, accept the privacy policies, and configure the applicable consent setting.

1. Click **[!UICONTROL Upload File]** and wait for the upload to finish.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Update]**.

The ad network may take a while to process audience updates.

## Edit a dynamic remarketing audience {#audience-dynamic-edit}

You can change a [!DNL Microsoft Advertising] dynamic remarketing audience's name, UET tag, and visitor type. You can't change its membership duration or edit multiple library audiences at once.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Select the check box next to one dynamic remarketing audience, and then click **[!UICONTROL Edit]** in the bulk actions toolbar.

1. Edit the **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]**, or **[!UICONTROL Whom to add to your audience]**.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Update]**.
-->

## Löschen einer dynamischen Remarketing-Zielgruppe {#audience-delete}

Sie können [!DNL Microsoft Advertising] dynamische Remarketing-Zielgruppen einzeln löschen. Andere [!DNL Google Ads] oder [!DNL Microsoft Advertising] Zielgruppentypen können nicht aus der Bibliothek gelöscht werden.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** aus dem Menü **[!UICONTROL Network]**.

1. Aktivieren Sie in Select das Kontrollkästchen neben einer dynamischen Remarketing-Zielgruppe.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Delete]**.

1. Klicken Sie in der Bestätigungsnachricht auf **[!UICONTROL Confirm]**.

## Alle Daten in ausgewählten Zeilen in die Zwischenablage kopieren {#copy-to-clipboard}

Kopieren Sie die sichtbaren Informationen in die ausgewählten Zeilen entsprechend den angewendeten Filtern und Spalten, die in der Ansicht sichtbar sind. Die Informationen werden als tabulatorgetrennte Werte (TSV) gespeichert.

1. Aktivieren Sie in Select das Kontrollkästchen neben jeder Zeile, deren Daten Sie kopieren möchten.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Verwalten von Zielgruppenzielen für [!DNL Google Ads] und [!DNL Microsoft Advertising]](audience-targets-manage.md)
>* [Verwalten von Zielgruppenausschlüssen für [!DNL Google Ads] und [!DNL Microsoft Advertising]](audience-exclusions.md)
