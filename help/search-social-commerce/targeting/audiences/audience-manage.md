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
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2151'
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

* **[!UICONTROL Edit Audience Library]:** Erstellen und bearbeiten Sie unterstützte Zielgruppen, wählen Sie Zeilen aus und löschen Sie unterstützte Zielgruppen.

### Verfügbare Aktionen

* [Erstellen einer  [!DNL ChatGPT Ads] benutzerdefinierten Zielgruppe aus einer Kundenliste](#audience-chatgpt-create)

* [Erstellen einer Zielgruppe für den Kundenabgleich aus einer Kundendatenliste](#audience-customer-list-create)

* [Eine  [!DNL Google Ads] Zielgruppe aus [!DNL Adobe] Zielgruppen erstellen](#audience-adobe-create)

* [Erstellen einer dynamischen Remarketing-Zielgruppe für Microsoft Advertising](#audience-dynamic-create)

* [Aktualisieren einer Zielgruppe für den Kundenabgleich mithilfe einer Kundendatenliste](#audience-customer-list-edit)

* [Bearbeiten einer dynamischen Remarketing-Zielgruppe](#audience-dynamic-edit)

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

## Erstellen einer Zielgruppe für den Kundenabgleich aus einer Kundendatenliste {#audience-customer-list-create}

*[!DNL Google Ads]- und [!DNL Microsoft Advertising]-Konten, die nur für den Kundenabgleich infrage kommen*

Für [!DNL Microsoft Advertising] kann die Datei E-Mail-Adressen enthalten. Für [!DNL Google Ads] kann die Datei E-Mail-Adressen, Postanschriften, Telefonnummern, Benutzer-IDs oder IDs von Mobilgeräten enthalten.

1. Bereiten Sie eine CSV-Datei von bis zu 10 MB mit den Kundendaten im gewünschten Format vor.

   Vor- und Nachnamen, E-Mail-Adressen und Telefonnummern müssen mit SHA-256 gehasht werden. Befolgen Sie die Formatierungsanforderungen des Anzeigennetzwerks für den ausgewählten Kennungstyp. Informationen zum Vorbereiten von Kundenabgleichlisten finden Sie in den [Formatierungsrichtlinien für Google Ads](https://support.google.com/google-ads/answer/7476159) oder in den [Microsoft Advertising-Anweisungen](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** aus dem Menü **[!UICONTROL Network]**.

1. Klicken Sie auf **[!UICONTROL Create Audience]**.

1. Wählen Sie in **[!UICONTROL Basic Settings]** das Anzeigennetzwerk und das Konto aus.

1. Wählen Sie in **[!UICONTROL Data Source]** die Option „Kundenliste“ aus.

1. Geben Sie **[!UICONTROL Audience Name]** ein und wählen Sie **[!UICONTROL Data Upload Type]** aus:

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]** oder **[!UICONTROL Mobile Device IDs]**.

     Benutzer-ID-Listen nur verwenden, wenn das Konto [!DNL Google Ads] berechtigt und für Benutzer-ID-Segmente angemeldet ist.

1. (Nur ID des Mobilgeräts listet) Select die **[!UICONTROL OS Type]** auf und geben Sie die **[!UICONTROL App ID]** ein.

   Verwenden Sie für eine Android-App ihren Paketnamen in [!DNL Google Play], z. B. `com.example.game` von `https://play.google.com/store/apps/details?id=com.example.game`. Verwenden Sie für eine iOS-App ihre Anwendungs-ID aus [!DNL App Store], z. B. `id284882215`. Ihr Entwicklungs-Team kann die ID bereitstellen.

1. Wählen Sie in **[!UICONTROL Select File]** die CSV-Datei von Ihrem Gerät oder Netzwerk aus.

1. Select Aktivieren Sie das Kontrollkästchen, um anzugeben, dass Sie mit den Datenschutzrichtlinien für [!DNL Adobe] und das Anzeigennetzwerk einverstanden sind.

1. ([!DNL Google Ads]; optional) Wenn Sie im Europäischen Wirtschaftsraum (EWR) oder im Vereinigten Königreich (UK) geschäftlich tätig sind und alle erforderlichen Benutzereinverständnisse eingeholt haben, aktivieren Sie das Kontrollkästchen „Einverständnis“, um den Einverständnisstatus für Werbung und Anzeigenpersonalisierung als **[!UICONTROL GRANTED]** zu senden.

   Wenn Sie das Kontrollkästchen deaktiviert lassen, wird der Einverständnisstatus als **[!UICONTROL UNSPECIFIED]** gesendet. [!DNL Google Ads] ignoriert Daten für Benutzer im EWR und in Großbritannien mit einem nicht spezifizierten Einverständnisstatus, was zu Datendiskrepanzen und Leistungsproblemen führen kann.

1. Klicken Sie auf **[!UICONTROL Upload File]** und warten Sie, bis der Upload abgeschlossen ist.

1. Konfigurieren Sie alle verbleibenden Zielgruppeneinstellungen, einschließlich **[!UICONTROL Membership Days]**, falls verfügbar.

   Die Mitgliedschaftstage geben an, wie lange Benutzer<!-- cookies --> in der Zielgruppe bleiben. Befolgen Sie die im Formular angezeigten Beschränkungen für das ausgewählte Konto und den ausgewählten Zielgruppentyp.

1. Klicken Sie auf **[!UICONTROL Review and Save]**.

1. Überprüfen Sie die Einstellungen. Um eine Einstellung zu ändern, klicken Sie im entsprechenden Abschnitt auf **[!UICONTROL Edit]**.

1. Klicken Sie auf **[!UICONTROL Create]**.

Die Verarbeitung der Datei kann im Anzeigennetzwerk bis zu 24 Stunden dauern. Siehe die [Google Ads-Dokumentation zu Customer Match und dessen Einschränkungen](https://support.google.com/displayvideo/answer/9539301).

## [!DNL Google Ads] Zielgruppen für Kundenabgleich aus [!DNL Adobe] Zielgruppen erstellen {#audience-adobe-create}

*Nur Werbetreibende mit einer Adobe Advertising-Adobe Audience Manager- oder Adobe Advertising-Adobe Analytics-Integration*

Für jedes ausgewählte Segment [!DNL Adobe] wird eine separate Zielgruppe [!DNL Google Ads] erstellt. Jede neue Zielgruppe hat denselben Namen wie die ursprüngliche [!DNL Adobe] Zielgruppe. Diese Zielgruppen können nicht in der Bibliothek bearbeitet werden.

1. Schließen Sie die Voraussetzungen ab:

   1. Bitten Sie einen [!DNL Adobe]-Administrator oder Account Manager, Zielgruppen für den Advertiser für den Kundenabgleich zu aktivieren.

   1. Implementieren Sie [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=de){target="_blank"} Version 2.0 oder höher.

   1. Stellen Sie das folgende Tag so hoch wie möglich auf den Web-Seiten des Werbetreibenden bereit, von denen aus die Zielgruppe verfolgt werden soll:

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      Ersetzen Sie `Advertising_Cloud_UserID` durch die eindeutige numerische Benutzer-ID des Werbetreibenden.

   1. Ein autorisierter Benutzer muss [die Synchronisierung mit dem Organisationskonto des Advertisers in Adobe CX Enterprise konfigurieren](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md).

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** aus dem Menü **[!UICONTROL Network]** und klicken dann auf **[!UICONTROL Create Audience]**.

1. Wählen Sie in **[!UICONTROL Basic Settings]** [!DNL Google Ads] und das Konto aus.

1. Wählen Sie in **[!UICONTROL Data Source]** die Option „Zielgruppe [!DNL Adobe]&quot; aus.

   Wenn Sie im Formular aufgefordert werden, sich an Ihren Adobe Account Manager zu wenden, ist die Funktion für den Advertiser nicht aktiviert. Sie können nicht fortfahren, bis es aktiviert ist.

1. Wählen Sie in **[!UICONTROL Adobe Audience]** ein oder mehrere verfügbare Segmente aus. Sie können die Liste durchsuchen.

1. Select zeigt die verfügbare Benutzer-ID-Option für die Kundenliste in **[!UICONTROL Audience Type]** an.

1. Select Aktivieren Sie das Kontrollkästchen, um anzugeben, dass Sie mit den Datenschutzrichtlinien für [!DNL Adobe] und das Anzeigennetzwerk einverstanden sind.

1. Konfigurieren Sie alle verbleibenden Zielgruppeneinstellungen, einschließlich **[!UICONTROL Membership Days]**, falls verfügbar.

   Befolgen Sie die im Formular angezeigten Beschränkungen für das ausgewählte Konto und den ausgewählten Zielgruppentyp.

1. Klicken Sie auf **[!UICONTROL Review and Save]**, überprüfen Sie die Einstellungen und klicken Sie dann auf **[!UICONTROL Create]**.

Search, Social und Commerce sendet automatisch eine [!DNL Google]-Tracking-URL zurück an jedes Quellsegment, damit [!DNL Google] die Zielgruppe verfolgen kann. Die Verarbeitung der Zielgruppe durch [!DNL Google] kann bis zu 24 Stunden dauern.

>[!TIP]
>
>Verwenden Sie für die Echtzeit-Segmentierung von Audience Manager erstellte Zielgruppen. [!DNL Analytics] Segmente, die mit Adobe CX Enterprise synchronisiert werden, haben möglicherweise kleinere Populationen, da sie täglich synchronisiert werden. Benutzende, die sich für ein Segment qualifizieren, werden möglicherweise erst am nächsten Tag einbezogen.

## Erstellen einer dynamischen Remarketing-Zielgruppe für Microsoft Advertising {#audience-dynamic-create}

Sie können mehrere dynamische Remarketing-Audiences mit demselben Tracking-Tag erstellen.

1. Implementieren Sie das UET-Tag (Universal Event Tracking) von [Microsoft Advertising mit den erforderlichen Produkt-ID- und Seitentypparametern](https://help.ads.microsoft.com/#apex/ads/en/56910/1/ #exp85) auf den entsprechenden Web-Seiten. Identifizieren Sie den Namen des Tags.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** aus dem Menü **[!UICONTROL Network]** und klicken dann auf **[!UICONTROL Create Audience]**.

1. Wählen Sie in **[!UICONTROL Basic Settings]** [!DNL Microsoft Advertising] und das Konto aus.

1. Wählen Sie in **[!UICONTROL Data Source]** die Option Dynamische Remarketing-Liste aus.

1. Geben Sie **[!UICONTROL Audience Name]** ein.

1. Wählen Sie in **[!UICONTROL Tag Name]** das UET-Tag auf den Web-Seiten aus, aus deren Benutzern die Zielgruppe besteht.

1. Wählen Sie in **[!UICONTROL Whom to add to your audience]** **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]** oder **[!UICONTROL Shopping Cart Abandoners]** aus.

1. Konfigurieren Sie alle verbleibenden Zielgruppeneinstellungen, einschließlich **[!UICONTROL Membership Days]**, falls verfügbar. Befolgen Sie die im Formular angegebenen Beschränkungen.

1. Klicken Sie auf **[!UICONTROL Review and Save]**, überprüfen Sie die Einstellungen und klicken Sie dann auf **[!UICONTROL Create]**.

Dynamische Remarketing-Audiences sind für das Targeting geeignet, sobald sie mindestens 300 Benutzer umfassen.

## Aktualisieren einer Zielgruppe für den Kundenabgleich mithilfe einer Kundendatenliste {#audience-customer-list-edit}

Nur *[!DNL Google Ads]- und [!DNL Microsoft Advertising]-Konten*

Sie können Zielgruppen für den Kundenabgleich aktualisieren, die aus Datendateien, aber nicht aus [!DNL Adobe] Zielgruppen erstellten [!DNL Google Ads] Zielgruppen erstellt wurden. Sie können Mitglieder hinzufügen oder löschen oder alle vorhandenen Mitglieder ersetzen. Sie können nicht mehrere Bibliotheks-Zielgruppen gleichzeitig bearbeiten oder die **[!UICONTROL Audience Name]**, **[!UICONTROL Data Source]** oder **[!UICONTROL Data Upload Type]** ändern.

1. Bereiten Sie eine CSV-Datei mit bis zu 10 MB im erforderlichen Format vor, wobei Sie denselben Datentyp wie bei der ursprünglichen Liste verwenden.

   Vor- und Nachnamen, E-Mail-Adressen und Telefonnummern müssen mit SHA-256 gehasht werden. Befolgen Sie die Formatierungsanforderungen des Anzeigennetzwerks für den ausgewählten Kennungstyp. Informationen zum Vorbereiten von Kundenabgleichlisten finden Sie in den [Formatierungsrichtlinien für Google Ads](https://support.google.com/google-ads/answer/7476159) oder in den [Microsoft Advertising-Anweisungen](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** aus dem Menü **[!UICONTROL Network]**.

1. Aktivieren Sie das Kontrollkästchen neben einer Zielgruppe und klicken Sie dann in der Symbolleiste für Massenaktionen auf **[!UICONTROL Edit]**.

1. (Nur ID des Mobilgeräts listet) Select die **[!UICONTROL OS Type]** auf und geben Sie **[!UICONTROL App ID]** erneut ein, wobei dieselbe Anwendung und dasselbe Betriebssystem wie die ursprüngliche Liste verwendet werden.

1. Wählen Sie in **[!UICONTROL Select Action]**:

   * **[!UICONTROL Add]:** Fügen Sie Mitglieder aus der hochgeladenen Datei hinzu, die sich noch nicht in der Zielgruppe befinden.

   * **[!UICONTROL Delete]:** Entfernen Sie Mitglieder aus der Zielgruppe in der hochgeladenen Datei.

   * **[!UICONTROL Replace]:** Ersetzen Sie alle vorhandenen Zielgruppenmitglieder durch die hochgeladenen Daten.

1. Wählen Sie in **[!UICONTROL Select File]** die CSV-Datei aus, akzeptieren Sie die Datenschutzrichtlinien und konfigurieren Sie die entsprechende Einverständniseinstellung.

   Jedes Mal, wenn Sie die Zielgruppe aktualisieren, müssen Sie eine neue Datei hochladen und die Datenschutzrichtlinien akzeptieren.

1. Klicken Sie auf **[!UICONTROL Upload File]** und warten Sie, bis der Upload abgeschlossen ist.

1. Klicken Sie auf **[!UICONTROL Review and Save]**, überprüfen Sie die Einstellungen und klicken Sie dann auf **[!UICONTROL Update]**.

Es kann eine Weile dauern, bis das Anzeigennetzwerk Zielgruppenaktualisierungen verarbeitet.

## Bearbeiten einer dynamischen Remarketing-Zielgruppe {#audience-dynamic-edit}

Sie können den Namen, das UET-Tag und den Besuchertyp einer [!DNL Microsoft Advertising] dynamischen Remarketing-Zielgruppe ändern. Sie können nicht mehrere Bibliotheks-Zielgruppen gleichzeitig bearbeiten.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** aus dem Menü **[!UICONTROL Network]**.

1. Aktivieren Sie in Select das Kontrollkästchen neben einer dynamischen Remarketing-Zielgruppe und klicken Sie dann in der Symbolleiste für Massenaktionen auf **[!UICONTROL Edit]**.

1. **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]** oder **[!UICONTROL Whom to add to your audience]** bearbeiten.

1. Konfigurieren Sie alle anderen Einstellungen, die im Formular bearbeitet werden können.

1. Klicken Sie auf **[!UICONTROL Review and Save]**, überprüfen Sie die Einstellungen und klicken Sie dann auf **[!UICONTROL Update]**.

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
