---
title: Verwalten von Zielgruppenausschlüssen für [!DNL Google Ads] und [!DNL Microsoft Advertising]
description: Erfahren Sie mehr über Google Ads und Microsoft Advertising-Zielgruppenausschlüsse, einschließlich der Löschung von Google Ads-Ausschlüssen.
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
source-wordcount: '458'
ht-degree: 0%
---
# Verwalten von Zielgruppenausschlüssen für [!DNL Google Ads] und [!DNL Microsoft Advertising]

Nur *[!DNL Google Ads]- und [!DNL Microsoft Advertising]-Konten*

>[!NOTE]
>
>Die Verfahren auf dieser Seite gelten nicht für [!DNL ChatGPT Ads]. Um benutzerdefinierte Zielgruppen aus einer [!DNL ChatGPT Ads]-Kampagne auszuschließen, wählen Sie sie in der Einstellung &quot;[!UICONTROL Exclude audience]&quot; in den [Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md) und nicht in der Ansicht [!UICONTROL Exclusions] aus.

Ein Zielgruppenausschluss verhindert, dass Anzeigen in einer Kampagne oder Anzeigengruppe Benutzern in einer bestimmten [Zielgruppe](audience-manage.md) angezeigt werden.

Ein vorhandener Zielgruppenausschluss kann in dieser Ansicht nicht bearbeitet werden.

Für [!DNL Google Ads] Konten können Sie jeden Zielgruppentyp ausschließen. Bei [!DNL Microsoft Advertising] Konten können Sie nur dynamische Remarketing-Zielgruppen ausschließen.

>[!NOTE]
>
>Ausschlüsse überschreiben immer [Zielgruppenziele](audience-targets-manage.md).

## Über die Ansicht [!UICONTROL Exclusions] {#audience-exclusions-view-about}

Die Ansicht [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions] listet die Zielgruppenausschlüsse in der gefilterten Ansicht für den ausgewählten Advertiser auf.

Zum Anzeigen der Daten ist die Berechtigung [!UICONTROL View Audiences] erforderlich. Das Erstellen von Ausschlüssen, das Auswählen von Zeilen und das Löschen unterstützter Ausschlüsse erfordern die Berechtigung [!UICONTROL Edit Audience Exclusions].

### Verfügbare Aktionen

* [Konfigurieren von Zielgruppenausschlüssen](#audience-exclusions-create)

* [Zielgruppenausschlüsse löschen](#audience-exclusions-delete)

* [Alle Daten in ausgewählten Zeilen in die Zwischenablage kopieren](#copy-to-clipboard)

## Konfigurieren von Zielgruppenausschlüssen {#audience-exclusions-create}

Zum Erstellen von Ausschlüssen ist die Berechtigung [!UICONTROL Edit Audience Exclusions] erforderlich.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Exclusions]**.

1. Klicken Sie auf **[!UICONTROL Create Exclusion]**.

1. Wählen Sie in **[!UICONTROL Basic Settings]** das Anzeigennetzwerk und das Konto aus.

1. Select - mindestens eine Zielgruppe aus dem Konto. Sie können die Liste durchsuchen.

   [!DNL Google Ads] Zielgruppen für den Kundenabgleich sind nur für Such- und Shopping-Kampagnen verfügbar.

1. Select : Mindestens eine Kampagne oder Anzeigengruppe, aus der bzw. der die Zielgruppen ausgeschlossen werden sollen:

   * Um eine Kampagne auszuwählen, klicken Sie auf den Auswahlkreis daneben in der Spalte **[!UICONTROL Campaigns]**.

   * Um einzelne Anzeigengruppen auszuwählen, klicken Sie auf den Pfeil neben einer Kampagne, um die Spalte **[!UICONTROL Adgroups]** anzuzeigen, und klicken Sie dann auf den Auswahlkreis neben jeder entsprechenden Anzeigengruppe.

   * Um bestimmte Kampagnen oder Anzeigengruppen zu finden, klicken Sie auf das Filtersymbol in der entsprechenden Spaltenüberschrift und geben Sie den Suchtext ein.

   Ihre Auswahl wird unter **[!UICONTROL Excluded]** im Bereich **[!UICONTROL Selection]** angezeigt. Sie können Kampagnen und deren Anzeigengruppen unabhängig voneinander auswählen.

1. Klicken Sie auf **[!UICONTROL Review and Save]**.

1. Überprüfen Sie die Auswahl. Um Änderungen vorzunehmen, klicken Sie im entsprechenden Abschnitt auf **[!UICONTROL Edit]**.

1. Klicken Sie auf **[!UICONTROL Create]**.

## Zielgruppenausschlüsse löschen {#audience-exclusions-delete}

Nur *[!DNL Google Ads]Ausschlüsse*

Sie können einen oder mehrere [!DNL Google Ads] Zielgruppenausschlüsse löschen. Das Löschen von [!DNL Microsoft Advertising] Ausschlüssen wird in dieser Ansicht nicht unterstützt.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Targeting]>[!UICONTROL Audiences]** und dann auf die Registerkarte **[!UICONTROL Exclusions]**.

1. (Optional) Filtern Sie die Liste, um bestimmte Zielgruppenausschlüsse einzuschließen.

1. Aktivieren Sie in Select das Kontrollkästchen neben jedem [!DNL Google Ads]-Ausschluss, der gelöscht werden soll. Schließen Sie keine Ausschlüsse aus einem anderen Werbenetzwerk in die Auswahl ein.

   Tipps zum Auswählen mehrerer Zeilen finden Sie unter &quot;[Mehrere Zeilen in Select](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Delete]**.

1. Klicken Sie in der Bestätigungsnachricht auf **[!UICONTROL Confirm]**.

## Alle Daten in ausgewählten Zeilen in die Zwischenablage kopieren {#copy-to-clipboard}

Kopieren Sie die sichtbaren Informationen in die ausgewählten Zeilen entsprechend den angewendeten Filtern und Spalten, die in der Ansicht sichtbar sind. Die Informationen werden als tabulatorgetrennte Werte (TSV) gespeichert.

1. Aktivieren Sie in Select das Kontrollkästchen neben jeder Zeile, deren Daten Sie kopieren möchten.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Zielgruppen verwalten](audience-manage.md)
>* [Verwalten von Zielgruppenzielen für [!DNL Google Ads] und [!DNL Microsoft Advertising]](audience-targets-manage.md)
