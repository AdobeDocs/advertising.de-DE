---
title: '[!DNL ChatGPT Ads] konversative Anzeigenkampagnen verwalten'
description: Erfahren Sie, wie Sie [!DNL ChatGPT Ads] Kampagnen, Anzeigengruppen und Chat-Card-Anzeigen erstellen und verwalten. Dies ist eine Beta-Funktion, mit der Anzeigen in Konversationen mit KI-Assistenten platziert werden.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '1660'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] konversative Anzeigenkampagnen, Anzeigengruppen und Anzeigen verwalten

*Beta-Funktion*

[!DNL ChatGPT Ads] Kampagnen, Anzeigengruppen und Chat-Card-Anzeigen in einem [Conversational Ads-Konto](account-manage.md) verwalten.

Die Nutzung von [!DNL ChatGPT Ads] wird Ihnen am Ende des Monats zusammen mit Ihren anderen Rechnungen in Rechnung gestellt. Bei Fragen zur Rechnungsstellung wenden Sie sich an Ihr Adobe Account Team.

## Die Ansicht [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] {#campaign-views-about}

Die Ansicht [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] enthält drei Registerkarten: [!UICONTROL Campaigns], [!UICONTROL Ad Groups] und [!UICONTROL Ads]. Auf jeder Registerkarte werden die Kampagnen, Anzeigengruppen oder Anzeigen für das ausgewählte Konto zusammen mit Leistungsdaten für den ausgewählten Datumsbereich aufgelistet. Leistungsdaten auf Kampagnen-, Anzeigengruppen- und Anzeigenebene umfassen [!UICONTROL Impressions], [!UICONTROL Clicks], [!UICONTROL Conversions], [!UICONTROL Media Cost], [!UICONTROL Total Cost], [!UICONTROL CTR], [!UICONTROL Avg CPC] und [!UICONTROL Avg CPM].

[!UICONTROL Media Cost] sind die Medienausgaben. [!UICONTROL Total Cost] beinhaltet Medienausgaben, [!DNL Adobe] Technologiegebühren und geschätzte Steuern. Die Kostenwerte entsprechen der Währung des Kontos [!DNL ChatGPT Ads].

### Verfügbare Aktionen

<!-- * [Refresh information about your campaigns](#refresh) -- Add topic below. -->

* [Kampagne erstellen](#campaign-create) oder [bearbeiten](#campaign-edit)

* [Erstellen](#ad-group-create) oder [Bearbeiten](#ad-group-edit) einer Anzeigengruppe für eine vorhandene Kampagne

* [Erstellen](#ad-create) oder [Bearbeiten](#ad-edit) einer Anzeige für eine vorhandene Anzeigengruppe

* [Aktivieren oder Anhalten einer Kampagne, Anzeigengruppe oder Anzeige](#pause-activate)

* [Archivieren einer Kampagne, Anzeigengruppe oder Anzeige](#archive)

* [Drilldown von Kampagnen zu Anzeigengruppen und Anzeigen](#drill-down)

* [Kampagne, Anzeigengruppe oder Anzeigenliste aktualisieren](#refresh)

## Kampagnen

### Erstellen einer [!DNL ChatGPT Ads] konversativen Anzeigenkampagne {#campaign-create}

Wenn Sie eine Kampagne erstellen, können Sie optional ihre erste Anzeigengruppe und -anzeige erstellen. Bei jedem Schritt wird diese Entität erstellt, sobald Sie auf **[!UICONTROL Next]** klicken, sodass Sie nicht zu einem vorherigen Schritt zurückkehren können. Wenn Sie später etwas ändern müssen, bearbeiten Sie es, sobald der Assistent geschlossen wird.

Für eine Kampagne mit dem Ziel [!UICONTROL Conversions] erstellen Sie zunächst [ein Konversionsereignis](conversion-event-create.md) für das Konto.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü auf die Registerkarte **[!UICONTROL Campaigns]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie oben rechts auf **[!UICONTROL Create]>[!UICONTROL Campaign]**.

1. Geben Sie die [Kampagneneinstellungen](#campaign-settings) an.

1. Klicken Sie auf **[!UICONTROL Next]**, um die Kampagneneinstellungen zu speichern.

1. Führen Sie einen der folgenden Schritte aus:

   * Wenn Sie keine Anzeigengruppe für die Kampagne erstellen möchten, klicken Sie auf **[!UICONTROL Close]**.

     >[!TIP]
     >
     >Informationen zum Erstellen einer Anzeigengruppe oder Anzeige später finden Sie unter &quot;[Erstellen einer Anzeigengruppe](#ad-group-create)&quot; oder &quot;[Erstellen einer Anzeige](#ad-create)&quot;.

   * (Optional) Erstellen Sie eine Anzeigengruppe:

     1. Geben Sie die [Anzeigengruppeneinstellungen](#ad-group-settings) an.

     1. Klicken Sie auf **[!UICONTROL Next]**, um die Anzeigengruppeneinstellungen zu speichern.

     1. (Optional) Wenn Sie keine Anzeige für die Kampagne erstellen möchten, klicken Sie auf **[!UICONTROL Close]**.

   * (Optional, nachdem Sie eine Anzeigengruppe erstellt haben) Erstellen einer Anzeige:

     1. Geben Sie die [Anzeigeneinstellungen](#ad-settings) an.

     1. Klicken Sie auf **[!UICONTROL Create ad]**.

### [!DNL ChatGPT Ads] Einstellungen für konversative Anzeigenkampagnen bearbeiten {#campaign-edit}

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü links auf **[!UICONTROL Campaigns]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. (Falls erforderlich) Klicken Sie über der Datentabelle auf die Registerkarte **[!UICONTROL Campaigns]**.

1. Halten Sie den Cursor über der Zeile und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Bearbeiten Sie die [Kampagneneinstellungen](#campaign-settings).

1. Klicken Sie auf **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] Einstellungen für konversative Anzeigenkampagnen {#campaign-settings}

**[!UICONTROL Campaign name]:** Ein eindeutiger Name für die Kampagne. Der Name muss mindestens drei Zeichen enthalten.

**[!UICONTROL Campaign type]:** (Schreibgeschützt) *Standard* ist der einzige verfügbare Typ.

**[!UICONTROL Objective]:** Die Metrik, auf die sich die Kampagne konzentrieren soll: *Reichweite*, *Klicks* oder *Konversionen*. Das Ziel bestimmt die verfügbaren [Anzeigengruppen-Angebotsstrategien](#ad-group-settings). Das Ziel kann nach der Erstellung der Kampagne nicht mehr geändert werden.

**[!UICONTROL Billing event]:** (Nur Kampagnen mit dem Ziel [!UICONTROL Conversions]) So werden Sie belastet: *Klicks (CPC)* (Standard) oder *Impressionen (CPM)*. Sie können das Abrechnungsereignis nach der Erstellung der Kampagne nicht ändern. Kampagnen mit dem Ziel [!UICONTROL Reach] werden für Impressionen in Rechnung gestellt, Kampagnen mit dem Ziel [!UICONTROL Clicks] für Klicks.

**[!UICONTROL Conversion event]** oder **[!UICONTROL Conversion events]:** Die [Konversionsereignisse](conversion-event-create.md) des Kontos, die für die Kampagne verwendet werden sollen:

* Kampagnen mit dem Ziel [!UICONTROL Conversions] erfordern ein Ereignis für die Optimierung. Sie können das Ereignis nach dem Erstellen der Kampagne nicht mehr ändern.

* Kampagnen mit dem Ziel [!UICONTROL Reach] oder [!UICONTROL Clicks] können optional mehrere Ereignisse verfolgen. Sie können die ausgewählten Ereignisse später ändern.

**[!UICONTROL Enable Tracking]:** Ob die auf Landingpages-Suffixen basierende Verfolgung für die Kampagne aktiviert werden soll. Für neue Kampagnen wird standardmäßig die Tracking-Einstellung[&#128279;](account-manage.md#account-settings) des Kontos verwendet. Sie können die Tracking-Einstellung für eine einzelne Kampagne ändern.

Wenn Sie das Tracking aktivieren, verwaltet DSP den Tracking-Parameter `ef_id` im Suffix der Landingpage, das an [!DNL OpenAI] gesendet wird. Für Konten mit einer Adobe Analytics-Integration verwaltet DSP auch den AMO-ID-Parameter (`s_kwcid`). Für die Adobe Analytics-Messung können Sie die [!DNL Analytics] Report Suites bestätigen, an die die [!DNL ChatGPT Ads]-Kontodaten in [&#x200B; den Kontoeinstellungen &#x200B;](account-manage.md#account-settings) gesendet werden.

Die Einstellung [!UICONTROL Enable Tracking] ist getrennt von den Tracking-Pixeln [!DNL OpenAI] und Konversionsereignissen.

**[!UICONTROL Landing page suffix]:** (Optional) Zusätzliche Parameter, die an die Landingpage-URL angehängt werden können, z. B. `utm_source=chatgpt&utm_medium=cpc`. Geben Sie die Parameter als `key=value` Paare ein, die durch `&` getrennt sind, ohne führende `?` oder `&` und ohne Leerzeichen.

**[!UICONTROL Locations]:** (Optional) Ein oder mehrere Länder, Bundesstaaten oder Städte als Ziel. Um alle unterstützten Speicherorte mit Ausnahme von Ausschlüssen auszuwählen, lassen Sie diese Einstellung leer. Um einen Speicherort zu finden, geben Sie mindestens zwei Zeichen in den Namen ein und wählen Sie dann den Speicherort in den Suchergebnissen aus.

**[!UICONTROL Excluded locations]:** (Optional) Ein oder mehrere Länder, Bundesstaaten oder Städte, in denen keine Anzeigen geschaltet werden sollen. Suchen und wählen Sie Standorte auf die gleiche Weise wie für [!UICONTROL Locations].

**[!UICONTROL Platforms]:** Die Plattformen, auf denen Anzeigen ausgeführt werden sollen: *Android-App*, *Android Web*, *Desktop Web*, *iOS-App* und *iOS Web*. Standardmäßig sind alle Plattformen ausgewählt. Select - mindestens eine Plattform.

**[!UICONTROL Include audience]:** (Optional) Eine oder mehrere [benutzerdefinierte Zielgruppen](audience-manage.md) für die Zielgruppe. Es können nur fertige Zielgruppen mit mindestens 25.000 übereinstimmenden Benutzern einbezogen werden.

**[!UICONTROL Exclude audience]:** (Optional) Eine oder mehrere [benutzerdefinierte Zielgruppen](audience-manage.md), die ausgeschlossen werden sollen. Zielgruppen müssen bereit sein, es gibt jedoch keine Mindestanzahl übereinstimmender Benutzer für Ausschlüsse. Es ist nicht möglich, dieselbe Zielgruppe gleichzeitig ein- und auszuschließen.

**[!UICONTROL Budget type]:** *Tägliches Budget* oder *Lebenszeitbudget*.

**[!UICONTROL Budget]:** Das Budget für den angegebenen Budgettyp in der Währung des Kontos. Der Wert muss größer als null (0) sein.

**[!UICONTROL Start date]:** Das Startdatum der Kampagne in der Zeitzone des Kontos.

**[!UICONTROL Set an end date]:** (Optional) Ermöglicht die Angabe eines Enddatums für die Kampagne. Wenn Sie diese Option auswählen, geben Sie **[!UICONTROL End date]** an.

## Anzeigengruppen

### Eine [!DNL ChatGPT Ads] Anzeigengruppe für eine vorhandene Kampagne erstellen {#ad-group-create}

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü auf die Registerkarte **[!UICONTROL Campaigns]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie oben rechts auf **[!UICONTROL Create]>[!UICONTROL Ad Group]**.

1. Geben Sie die [Anzeigengruppeneinstellungen](#ad-group-settings) an, einschließlich der übergeordneten Kampagne.

1. Klicken Sie auf **[!UICONTROL Create ad group]**.

## [!DNL ChatGPT Ads] Anzeigengruppe bearbeiten {#ad-group-edit}

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü links auf **[!UICONTROL Campaigns]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie über der Datentabelle auf die Registerkarte **[!UICONTROL Ad Groups]**.

1. Halten Sie den Cursor über der Zeile und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Einstellungen für die [Anzeigengruppe](#ad-group-settings) bearbeiten.

1. Klicken Sie auf **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] Anzeigengruppeneinstellungen {#ad-group-settings}

**[!UICONTROL Parent campaign]:** (Nur Anzeigengruppen für bestehende Kampagnen) Die Kampagne, zu der die Anzeigengruppe gehört.

**[!UICONTROL Ad group name]:** Ein eindeutiger Name für die Anzeigengruppe. Der Name muss mindestens drei Zeichen enthalten.

**[!UICONTROL Bid strategy]:** (Nur Kampagnen mit dem Ziel [!UICONTROL Clicks] oder [!UICONTROL Conversions]) Wie Gebote festgelegt werden:

* **[!UICONTROL Autobid]:** (der Standard für neue Anzeigengruppen) Legt automatisch Angebote fest, um die meisten Klicks oder Konversionen je nach Kampagnenziel im Kampagnenbudget zu erhalten.

* **[!UICONTROL Target CPC]:** (Kampagnen nur mit dem Ziel [!UICONTROL Clicks]) werden auf durchschnittliche Kosten pro Klick optimiert.

* **[!UICONTROL Target CPA]:** (Kampagnen nur mit dem Ziel [!UICONTROL Conversions]) werden auf die durchschnittlichen Kosten pro Konversion optimiert.

Vorhandene Anzeigengruppen, die ein manuelles Maximalgebot verwenden, zeigen ebenfalls [!UICONTROL Manual: Max bid] an. Der Gebotsbetrag ist schreibgeschützt und wird beibehalten, es sei denn, Sie wechseln zu [!UICONTROL Autobid], [!UICONTROL Target CPC] oder [!UICONTROL Target CPA].

**[!UICONTROL Target CPC]** oder **[!UICONTROL Target CPA]:** (Wenn Sie eine Ziel-Bid-Strategie auswählen) Der durchschnittliche Betrag, den Sie pro Klick oder Konversion zahlen möchten, in der Währung des Kontos. Der Wert muss größer als null (0) sein. Einzelne Klicks oder Konversionen können mehr oder weniger als das Ziel kosten; das Ziel ist kein Maximalgebot.

**[!UICONTROL Maximum CPM bid]:** (Nur Kampagnen mit dem Ziel [!UICONTROL Reach]) Der maximale Betrag, den Sie für 1.000 Impressionen zahlen, in der Währung des Kontos. Der Wert muss größer als null (0) sein. Höhere Gebote können mehr Auktionen gewinnen.

**[!UICONTROL Context hints]:** (Optional) Eine Beschreibung der Konversationen, Themen oder Schlüsselwörter, für die Ihre Produkte oder Services relevant sind. Diese Hinweise leiten den Abgleich an, sind aber keine exakt übereinstimmenden Zielgruppenbestimmungsregeln.

## Anzeigen

### Erstellen einer [!DNL ChatGPT Ads]-Chat-Kartenanzeige für eine vorhandene Anzeigengruppe {#ad-create}

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü auf die Registerkarte **[!UICONTROL Campaigns]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie oben rechts auf **[!UICONTROL Create]>[!UICONTROL Ad]**.

1. Geben Sie die [Anzeigeneinstellungen](#ad-settings) an, einschließlich der übergeordneten Kampagne und der Anzeigengruppe.

1. Klicken Sie auf **[!UICONTROL Create ad]**.

## Bearbeiten einer [!DNL ChatGPT Ads]-Chat-Karten-Anzeige {#ad-edit}

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü links auf **[!UICONTROL Campaigns]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie über der Datentabelle auf die Registerkarte **[!UICONTROL Ads]**.

1. Halten Sie den Cursor über der Zeile und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Einstellungen für [Anzeige](#ad-settings) bearbeiten.

1. Klicken Sie auf **[!UICONTROL Save]**.

### Einstellungen für [!DNL ChatGPT Ads] Chat-Karte {#ad-settings}

**[!UICONTROL Parent campaign]** und **[!UICONTROL Parent ad group]:** (Nur Anzeigen in vorhandenen Anzeigengruppen) Die Kampagne und Anzeigengruppe, zu der die Anzeige gehört.

**[!UICONTROL Ad name]:** Ein eindeutiger Name für die Anzeige. Der Name muss mindestens drei Zeichen enthalten.

**[!UICONTROL Ad URL (Link)]:** Die Landingpage-URL, beginnend mit `http://` oder `https://`.

**[!UICONTROL Title (headline)]:** Die Anzeigenüberschrift. Der Titel muss zwischen 3 und 50 Zeichen lang sein. **Hinweis:** Der Titel kann bei einigen Platzierungstypen abgeschnitten sein.

**[!UICONTROL Description]:** Der Haupttext der Anzeige. Die Beschreibung muss zwischen 3 und 100 Zeichen lang sein.

**[!UICONTROL Ad image]:** Ein JPG- oder PNG-Bild, das in die Anzeige aufgenommen werden soll. Um ein Bild hochzuladen, klicken Sie auf (neue Anzeigen) **[!UICONTROL Upload image (PNG/JPG)]** oder **[!UICONTROL Change image]**, suchen Sie dann eine Datei auf Ihrem Gerät oder Netzwerk und wählen Sie sie aus.

**[!UICONTROL Preview]:** Eine Vorschau der Anzeige, basierend auf den Anzeigeneinstellungen.

## Aktivieren oder Pausieren einer [!DNL ChatGPT Ads]-Kampagne, -Anzeigengruppe oder -Anzeige {#pause-activate}

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü links auf **[!UICONTROL Campaigns]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Suchen Sie auf der Registerkarte **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** oder **[!UICONTROL Ads]** die Zeile.

1. Führen Sie in der Spalte **[!UICONTROL Active]** einen der folgenden Schritte aus:

   * Um ein pausiertes Element zu aktivieren, aktivieren Sie den Umschalter (rechts).

   * Um ein aktives Element anzuhalten, deaktivieren Sie den Umschalter (links).

## Archivieren einer [!DNL ChatGPT Ads]-Kampagne, -Anzeigengruppe oder -Anzeige {#archive}

Durch die Archivierung wird die Kampagne, die Anzeigengruppe oder die Anzeige dauerhaft aus den [!UICONTROL Conversational Ads] Ansichten entfernt.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü links auf **[!UICONTROL Campaigns]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Halten Sie den Cursor auf der Registerkarte **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** oder **[!UICONTROL Ads]** über der Zeile und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Archive]**.

## Drilldown von [!DNL ChatGPT Ads] Kampagnen zu Anzeigengruppen und Anzeigen {#drill-down}

* Klicken Sie auf eine Kampagnenzeile, um nur deren Anzeigengruppen auf der Registerkarte **[!UICONTROL Ad Groups]** anzuzeigen, oder klicken Sie auf eine Anzeigengruppenzeile, um nur deren Anzeigen auf der Registerkarte **[!UICONTROL Ads]** anzuzeigen.

Um den Filter zu entfernen und alle Zeilen in der Ansicht anzuzeigen, klicken Sie im Filter über der Datentabelle auf **X**.

## Kampagne, Anzeigengruppe oder Anzeigenliste aktualisieren {#refresh}

Zeigen Sie erneut die Liste der Kampagnen, Anzeigengruppen oder Anzeigen an, wenn andere Benutzer Änderungen oder Ergänzungen vorgenommen haben.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie in der Ansicht **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** oder **[!UICONTROL Ads]** auf **[!UICONTROL Refresh]** über der Datentabelle.

>[!MORELIKETHIS]
>
>* [Über [!DNL ChatGPT Ads] in DSP](about.md)
>* [Konversative Werbekonten verwalten](account-manage.md)
>* [Konversionsereignis erstellen](conversion-event-create.md)
>* [Benutzerdefinierte Zielgruppen verwalten](audience-manage.md)
>* [Änderungsverlauf anzeigen](change-history-view.md)
