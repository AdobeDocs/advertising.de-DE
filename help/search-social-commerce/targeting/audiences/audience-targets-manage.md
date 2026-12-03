---
title: Verwalten von Zielgruppenzielen für [!DNL Google Ads] und [!DNL Microsoft Advertising]
description: Erfahren Sie, wie Sie Zielgruppenziele und ihre Angebotsanpassungen für Google Ads und Microsoft Advertising verwalten.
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
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '787'
ht-degree: 0%
---
# Verwalten von Zielgruppenzielen für [!DNL Google Ads] und [!DNL Microsoft Advertising]

Nur *[!DNL Google Ads]- und [!DNL Microsoft Advertising]-Konten*

>[!NOTE]
>
>Die Verfahren auf dieser Seite gelten nicht für [!DNL ChatGPT Ads]. Um benutzerdefinierte Zielgruppen in einer [!DNL ChatGPT Ads]-Kampagne auszuwählen, wählen Sie sie in der Einstellung &quot;[!UICONTROL Include audience]&quot; in den [Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md) und nicht in der Ansicht [!UICONTROL Targets] aus.

[!DNL Google Ads] Kampagnen und Anzeigengruppen sowie [!DNL Microsoft Advertising] Anzeigengruppen können bestimmte [Zielgruppen](audience-manage.md) aus demselben Anzeigennetzwerk ansprechen. Das Anzeigennetzwerk bestimmt, wie groß eine Zielgruppe sein muss, um anvisiert zu werden.

Eine Audience-Zielgruppe verknüpft eine bestehende Audience mit einer Kampagne oder Anzeigengruppe. Sie können die Angebotsanpassung und den Status vorhandener Ziele bearbeiten.

>[!NOTE]
>
>[Zielgruppenausschlüsse](audience-exclusions.md) überschreiben immer Ziele.

## Über die Ansicht [!UICONTROL Targets] {#audience-targets-view-about}

Die Ansicht [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Targets] listet die Zielgruppenziele in der gefilterten Ansicht für den ausgewählten Advertiser auf.

Zum Anzeigen der Daten ist die Berechtigung [!UICONTROL View Audiences] erforderlich. Das Erstellen, Bearbeiten, Ändern des Status von und das Löschen von Zielen erfordern die Berechtigung [!UICONTROL Edit Audience Targets].

### Verfügbare Aktionen

* [Zielgruppenziele konfigurieren](#audience-targets-create)

* [Bearbeiten der Zielgruppen-Bid-Anpassungen und des Status](#audience-targets-edit)

* [Ändern des Status von Audience-Zielen oder Löschen von Audience-Zielen](#audience-targets-status)

* [Alle Daten in ausgewählten Zeilen in die Zwischenablage kopieren](#copy-to-clipboard)

## Zielgruppenziele konfigurieren {#audience-targets-create}

Zum Erstellen von Zielen ist die Berechtigung [!UICONTROL Edit Audience Targets] erforderlich.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Targets]**.

1. Klicken Sie auf **[!UICONTROL Create Target]**.

1. Wählen Sie in **[!UICONTROL Basic Settings]** das Anzeigennetzwerk und das Konto aus.

1. Select - mindestens eine Zielgruppe aus dem Konto. Sie können die Liste durchsuchen.

   [!DNL Google Ads] Zielgruppen für den Kundenabgleich sind nur für Such- und Shopping-Kampagnen verfügbar.

1. Mindestens eine Kampagne oder Anzeigengruppe in Select, die angesprochen werden soll:

   * Um eine Kampagne auszuwählen, klicken Sie auf den Auswahlkreis daneben in der Spalte **[!UICONTROL Campaigns]**.

   * Um einzelne Anzeigengruppen auszuwählen, klicken Sie auf den Pfeil neben einer Kampagne, um die Spalte **[!UICONTROL Adgroups]** anzuzeigen, und klicken Sie dann auf den Auswahlkreis neben jeder entsprechenden Anzeigengruppe.

   * Um bestimmte Kampagnen oder Anzeigengruppen zu finden, klicken Sie auf das Filtersymbol in der entsprechenden Spaltenüberschrift und geben Sie den Suchtext ein.

   Ihre Auswahl wird unter **[!UICONTROL Included]** im Bereich **[!UICONTROL Selection]** angezeigt. Sie können Kampagnen und deren Anzeigengruppen unabhängig voneinander auswählen.

1. Klicken Sie auf **[!UICONTROL Review and Save]**.

1. Überprüfen Sie die Auswahl. Um Änderungen vorzunehmen, klicken Sie im entsprechenden Abschnitt auf **[!UICONTROL Edit]**.

1. Klicken Sie auf **[!UICONTROL Create]**.

Um nach dem Erstellen der Ziele optional eine Angebotsanpassung festzulegen, [bearbeiten Sie die Ziele](#audience-targets-edit).

## Bearbeiten der Zielgruppen-Bid-Anpassungen und des Status {#audience-targets-edit}

Sie können jeweils ein oder mehrere Zielgruppenziele bearbeiten. Ihre Änderungen gelten für alle ausgewählten Ziele.

Sie können die Bid-Anpassung eines einzelnen Ziels auch direkt in der Datentabelle bearbeiten, indem Sie in der Spalte **[!UICONTROL Bid Adjustment]** auf seinen Wert klicken.

>[!NOTE]
>
>Search, Social und Commerce optimieren den Angebotsmodifikator automatisch, wenn die übergeordnete Kampagne die CPC-Angebotsstrategie verwendet und sich in einem Portfolio befindet, das so konfiguriert ist, dass die Angebotsanpassungswerte für Zielgruppenziele automatisch optimiert werden. Angebotsmodifikatoren für [!DNL Microsoft Advertising] dynamische Remarketing-Audience-Ziele werden nicht optimiert.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Targets]**.

1. Aktivieren Sie in Select das Kontrollkästchen neben jeder zu bearbeitenden Zielgruppe.

   Tipps zum Auswählen mehrerer Zeilen finden Sie unter &quot;[Mehrere Zeilen in Select](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Edit]**.

1. Bearbeiten Sie die [Audience-Zieleinstellungen](#audience-targets-edit-settings).

   Lassen Sie ein Feld unverändert, um den vorhandenen Wert beizubehalten.

1. Klicken Sie auf **[!UICONTROL Save]**.

## Ändern des Status von Audience-Zielen oder Löschen von Audience-Zielen {#audience-targets-status}

Sie können ein aktives Audience-Ziel anhalten, um die Gebotsabgabe für dieses Ziel zu deaktivieren, und später die Gebotsabgabe durch Aktivierung fortsetzen. Sie können auch aktive oder pausierte Ziele löschen.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Targets]**.

1. (Optional) Filtern Sie die Liste, um bestimmte Zielgruppenziele einzuschließen.

1. Aktivieren Sie das Kontrollkästchen neben jeder Zielgruppe, deren Status Sie ändern möchten, in Select.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf eine der folgenden Optionen:

   * **[!UICONTROL Activate]**, um die ausgewählten Ziele zu aktivieren.

   * **[!UICONTROL Pause]**, um die ausgewählten Ziele anzuhalten.

   * **[!UICONTROL Delete]**, um die ausgewählten Ziele zu löschen.

1. Klicken Sie in der Bestätigungsnachricht auf **[!UICONTROL Confirm]**.

## Alle Daten in ausgewählten Zeilen in die Zwischenablage kopieren {#copy-to-clipboard}

Kopieren Sie die sichtbaren Informationen in die ausgewählten Zeilen entsprechend den angewendeten Filtern und Spalten, die in der Ansicht sichtbar sind. Die Informationen werden als tabulatorgetrennte Werte (TSV) gespeichert.

1. Aktivieren Sie in Select das Kontrollkästchen neben jeder Zeile, deren Daten Sie kopieren möchten.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Copy]**.

## Audience-Zielgruppeneinstellungen {#audience-targets-edit-settings}

*Vorhandene Zielgruppenziele*

**[!UICONTROL Bid Modifier]:** Ändern der Anpassung des Zielgruppen-Angebots:

* *[!UICONTROL Set To]:* Ersetzen Sie die vorhandene Gebotsanpassung durch den angegebenen Prozentsatz.

* *[!UICONTROL Increase]:* Erhöhen Sie den vorhandenen Wert um den angegebenen Prozentsatz.

* *[!UICONTROL Decrease]:* Verringern Sie den vorhandenen Wert um den angegebenen Prozentsatz.

Geben Sie für [!UICONTROL Increase] und [!UICONTROL Decrease] einen nicht negativen Wert ein.

Bei einem festgelegten Wert wird das Gebot bei 0 % nicht angepasst. Andere unterstützte Werte liegen zwischen -90 % und 900 %. Wenn beispielsweise das Gebot auf Keyword-Ebene 1 USD und die Anpassung der Zielgruppengebote 50 % beträgt, erhöht sich das Gebot für diese Zielgruppe auf 1,50 USD.

**[!UICONTROL Status]:** Select **[!UICONTROL Active]**, um Gebote zu aktivieren, oder **[!UICONTROL Paused]**, um Gebote für die Zielgruppe zu deaktivieren.

Wenn Sie eine einzelne Zielgruppe bearbeiten, wird ihr aktueller Status ausgewählt. Beim Bearbeiten mehrerer Ziele zeigt das Feld zunächst **[!UICONTROL No change]** an.

**[!UICONTROL Project Name]:** Ein optionaler Name für den Bearbeitungsauftrag, der in **[!UICONTROL ADDITIONAL DETAILS]** verfügbar ist. Es wird automatisch ein Name generiert, den Sie ändern können.

**[!UICONTROL Description]:** Eine optionale Beschreibung des Bearbeitungsvorgangs, verfügbar in **[!UICONTROL ADDITIONAL DETAILS]**.

>[!MORELIKETHIS]
>
>* [Zielgruppen verwalten](audience-manage.md)
>* [Verwalten von Zielgruppenausschlüssen für [!DNL Google Ads] und [!DNL Microsoft Advertising]](audience-exclusions.md)
