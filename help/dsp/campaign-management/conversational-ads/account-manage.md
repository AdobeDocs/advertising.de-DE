---
title: '[!DNL ChatGPT Ads] Konten für konversale Anzeigen verwalten'
description: Erfahren Sie, wie Sie Konten für [!DNL ChatGPT Ads] Chat-Card-Anzeigen erstellen und verwalten. Dies ist eine Beta-Funktion, mit der Anzeigen in Konversationen mit dem KI-Assistenten platziert werden.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 37ea9dd1c1391cd814615d95a001e9950a578791
workflow-type: tm+mt
source-wordcount: '1062'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] Konten für konversale Anzeigen verwalten

*Beta-Funktion*

Durch die Integration von Adobe DSP mit [!DNL OpenAI Ads] können Sie [!DNL ChatGPT Ads] Chatkartenanzeigen ausführen, die in [!DNL ChatGPT] Konversationen angezeigt werden. Für diese Funktion erstellt DSP ein Werbekonto für Gespräche und kauft Medien im Namen Ihres Unternehmens. Der Zugriff auf das Werbekonto über ads.openai.com ist nicht möglich. Verwenden Sie diese Funktion, um KI-Medien zu testen, ohne eine direkte Beziehung zu [!DNL ChatGPT Ads] herzustellen.

Sie verwalten Ihre [!DNL ChatGPT Ads] Werbekonten für Konversationen - einschließlich der Kampagnen, Anzeigengruppen und Anzeigen - getrennt von Ihren regulären DSP-Kampagnen, die anders strukturiert sind. Außerdem [zeigen Sie Leistungsdaten für [!DNL ChatGPT Ads] Kampagnen, Anzeigengruppen und Anzeigen](campaign-manage.md#campaign-views-about) getrennt von Ihren DSP-Kampagnen an.

Innerhalb von [!UICONTROL Conversational Ads] können Sie auch [Tracking-Pixel erstellen](conversion-pixel-create.md) und [Konversionsereignisse](conversion-event-create.md), [benutzerdefinierte Zielgruppen verwalten](audience-manage.md) und [den Änderungsverlauf anzeigen](change-history-view.md) für Ihre Konten.

## Eignung

Die folgende Eigenschaft bestimmt die Eignung für diese Funktion:

* **Bestehende [!DNL Search, Social, & Commerce] Kunden:** Wenn Ihr Advertiser bereits [!DNL Search, Social, & Commerce] verwendet, dann erstellen und verwalten [seine [!DNL ChatGPT Ads] Kampagnen in Search, Social und Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md) anstatt in DSP.

* **Eingeschränkte Branchen:** Werbetreibende in allen Kategorien können Werbekonten für Konversationen erstellen. Eingeschränkte Kategorien wie Finanzdienstleistungen und Gesundheitswesen erfordern eine zusätzliche [!DNL OpenAI]-Überprüfung und werden von Fall zu Fall genehmigt. Die Kontoerstellung garantiert keine Bereitstellung von Werbung.

Wenn der ausgewählte Advertiser nicht infrage kommt, geben die Registerkarten [!UICONTROL Accounts] und [!UICONTROL Campaigns] den Grund an. Sie können mit dem Advertiser-Selektor immer noch zu einem anderen Advertiser wechseln.

Um die Funktion zu verwenden, wenden Sie sich an Ihr Adobe Account Team , um den Onboarding-Prozess zu starten.

## Fakturierung

Die Nutzung von [!DNL ChatGPT Ads] wird Ihnen am Ende des Monats in Rechnung gestellt. Dabei werden die Abrechnungswährung und die Zeitzone für die Abrechnung für Ihr DSP-Konto verwendet (unabhängig von der [Währung und Zeitzone, die für das  [!DNL ChatGPT Ads] Konto](#account-settings) verwendet wurde). Bei Fragen zur Rechnungsstellung wenden Sie sich an Ihr Adobe Account Team.

## Die Ansicht [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] {#accounts-view}

Die Registerkarte [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] listet die [!DNL OpenAI] Konten für den ausgewählten Advertiser auf. Zu den Informationen für jedes Konto gehören:

**[!UICONTROL Status]:** Ob das Konto derzeit Anzeigen ausführt: *Aktiv* oder *Angehalten*. Sie können den Status eines Kontos nicht ändern. Wenden Sie sich an Ihr Adobe-Accountteam, wenn Sie ein Konto anhalten oder reaktivieren möchten.

**[!UICONTROL Review status]:** Der [!DNL OpenAI] Überprüfungsstatus: *Wird geprüft*, *Genehmigt* oder *Nicht genehmigt*. Halten Sie den Cursor aus folgendem Grund über den Status, falls einer verfügbar ist.

**[!UICONTROL Active campaigns]:** Die Anzahl der derzeit aktiven Kampagnen im Konto.

**[!UICONTROL Media Cost]:** Die Medienausgaben des Kontos.

**[!UICONTROL Total Cost]:** Die Medienausgaben des Kontos plus [!DNL Adobe] Technologiegebühren und geschätzte Steuer.

**[!UICONTROL Conversions]:** Die Anzahl der für das Konto gemeldeten Konversionen.

### Verfügbare Aktionen

* [Kontobeschränkungen anzeigen](#account-limits)

<!-- * [Refresh information about your accounts](#refresh) -- Add topic below. -->

* [Konto erstellen](#account-create)

* [Konto bearbeiten](#account-edit)

* [Kontoliste aktualisieren](#account-refresh)

* [Zurück zum DSP-Hauptmenü](#return-to-menu)

## Konten verwalten

### Kontobeschränkungen anzeigen {#account-limits}

Mit einem Konto-Limit werden die Gesamtausgaben eines Kontos über einen bestimmten Datumsbereich begrenzt. Sie können die Limits eines Kontos anzeigen, aber nur Ihr Adobe-Account-Team kann die Limits erstellen, bearbeiten oder entfernen.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Halten Sie in der Ansicht **[!UICONTROL Accounts]** den Cursor über die Zeile Konto und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL View account limit]**.

Auf der Seite [!UICONTROL Account limits] werden alle Beschränkungen für das Konto aufgelistet:

**[!UICONTROL Name]:** Der Name des Limits.

**[!UICONTROL Amount]:** Die Gesamtausgabenobergrenze für den Limitzeitraum.

**[!UICONTROL Period]:** Der Datumsbereich, für den das Limit gilt.

**[!UICONTROL Status]:** *aktiv*, *bevorstehende* oder *Abgeschlossen*.

**[!UICONTROL Media Cost]:** Der Betrag, der innerhalb des Limits bisher ausgegeben wurde.

>[!NOTE]
>
>Sie können abgeschlossene Limits nicht bearbeiten oder entfernen und Limitperioden für dasselbe Konto können sich nicht überschneiden.

### [!DNL ChatGPT Ads] Werbekonto für Konversationen erstellen {#account-create}

Um mehr als zwei [!DNL ChatGPT Ads] Konten für einen Advertiser zu erstellen, wenden Sie sich an Ihr Adobe-Account-Team.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Führen Sie einen der folgenden Schritte aus:

   * (Nur Ihr erstes Konto) Klicken Sie auf dem Willkommensbildschirm auf **[!UICONTROL Create an Account]**.

   * Wählen Sie in der Ansicht **[!UICONTROL Accounts]** einen Advertiser aus und klicken Sie dann auf **[!UICONTROL Create Account]**.

1. Geben Sie die [Kontoeinstellungen](#account-settings) an.

1. Select aktiviert das Kontrollkästchen **[!UICONTROL I agree to these terms and conditions.]**.

1. Klicken Sie auf **[!UICONTROL Create account]**.

Neue Konten werden in angehaltenem Zustand erstellt, während [!DNL OpenAI] sie überprüft. DSP aktiviert das Konto, sobald es genehmigt wurde.

### [!DNL ChatGPT Ads] Werbekonto für Konversationen bearbeiten {#account-edit}

Sie können den Kontonamen, den Firmennamen, den Markennamen, die Website und das Favicon eines Kontos bearbeiten, nachdem Sie es erstellt haben.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Halten Sie in der Ansicht **[!UICONTROL Accounts]** den Cursor über die Zeile Konto und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Edit account]**.

1. [Kontoeinstellungen](#account-settings) bearbeiten.

1. Klicken Sie auf **[!UICONTROL Save changes]**.

>[!IMPORTANT]
>
>Wenn Sie den legalen Geschäftsnamen, den Markennamen, die Website oder das Favicon ändern, wird die Überprüfung von [!DNL OpenAI] für das Konto neu gestartet. Das Konto wird erst dann erneut Anzeigen schalten, wenn das Konto erneut genehmigt wurde.

### Kontoliste aktualisieren {#account-refresh}

Erneutes Anzeigen der Liste der Konten, wenn andere Benutzer möglicherweise Änderungen oder Ergänzungen vorgenommen haben.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie in der Ansicht **[!UICONTROL Accounts]** auf **[!UICONTROL Refresh]** über der Kontoliste.

### Zurück zum DSP-Hauptmenü {#return-to-menu}

* Klicken Sie über dem Hauptmenü auf **[!UICONTROL Back to DSP]**.

### [!DNL ChatGPT Ads] Einstellungen für Werbekonto mit Konversationsanzeige {#account-settings}

**[!UICONTROL Account name]:** Der Name, mit dem das Werbekonto bei der Verwaltung identifiziert wird.

**[!UICONTROL Use this as your brand and legal business name]:** Verwendet den Kontonamen sowohl als Markennamen als auch als legalen Unternehmensnamen. Diese Option ist standardmäßig ausgewählt. Deaktivieren Sie das Kontrollkästchen, um separate Namen einzugeben.

**[!UICONTROL Legal business name]:** (Wenn Sie separate Namen verwenden) Der registrierte Unternehmensname, wie in offiziellen Dokumenten angezeigt. [!DNL OpenAI] verwendet diesen Namen für die Überprüfung und Abrechnung.

**[!UICONTROL Brand name]:** (Wenn Sie separate Namen verwenden) Der Name, der Benutzern angezeigt wird, die Ihre Anzeigen in [!DNL ChatGPT] sehen.

Konto-, juristische Geschäfts- und Markennamen müssen jeweils 2-1000 Zeichen enthalten und dürfen nicht `<` oder `>` enthalten.

**[!UICONTROL Advertiser Website]:** Die URL der Website des Werbetreibenden, beginnend mit `http://` oder `https://`.

**[!UICONTROL Country]:** Das Land, in dem die Organisation gesetzlich registriert ist (nicht das Land, in dem Sie Anzeigen schalten). Es muss dasselbe Land sein, das auch für den DSP-Vertrag der Organisation verwendet wird. Sie können diesen Wert nach dem Speichern des Kontos nicht mehr ändern.

**[!UICONTROL Currency]:** (Schreibgeschützt) Die Währung, die Ihr Adobe-Konto-Team für das [!DNL ChatGPT Ads]-Konto einrichtet. Dies kann sich von der Währung für Ihr DSP-Konto unterscheiden, die an anderer Stelle in DSP angezeigt wird. **Hinweis:** Unabhängig von diesem Wert werden alle Nutzungsrechnungen in der *Abrechnungswährung* erstellt, die für das DSP-Konto verwendet wird.

**[!UICONTROL Timezone]:** (Schreibgeschützt) Die Zeitzone, die Ihr Adobe-Konto-Team für das [!DNL ChatGPT Ads]-Konto einrichtet. Dies kann sich von der Zeitzone für Ihr DSP-Konto unterscheiden, die an anderer Stelle in DSP sichtbar ist. **Hinweis:** Unabhängig von diesem Wert stellen alle Nutzungsrechnungen die *Abrechnungszeitzone* dar, die für das DSP-Konto verwendet wird.

**[!UICONTROL Favicon]:** Das mit dem Markennamen in Ihren Anzeigen angezeigte Bild. Die Datei muss im JPG-, PNG- oder WEBP-Format und mindestens 256 x 256 Pixel groß sein.

Um ein Symbol hochzuladen, klicken Sie auf **[!UICONTROL Upload favicon]** (neue Konten) oder **[!UICONTROL Replace favicon]** (vorhandene Konten) und suchen Sie dann eine Datei auf Ihrem Gerät oder Netzwerk und wählen Sie sie aus.

**[!UICONTROL Enable Tracking]:** Ob das Tracking für neue Kampagnen standardmäßig aktiviert werden soll. Die Einstellung ist standardmäßig deaktiviert. Neue Kampagnen beginnen mit dieser Einstellung.

Für die pixelbasierte Konversionsmessung ist ein separates [Tracking-Pixel](conversion-pixel-create.md) und [Konversionsereignis](conversion-event-create.md) erforderlich.

**[!UICONTROL I agree to these terms and conditions.]:** (Nur neue Konten) Ein Kontrollkästchen, das angibt, dass Sie den rechtlichen Bedingungen zustimmen. Select aktiviert das Kontrollkästchen zum Erstellen eines Kontos.

>[!MORELIKETHIS]
>
>* [Konversative Anzeigenkampagnen verwalten](campaign-manage.md)
