---
title: Verwalten von Kampagnen
description: Erfahren Sie, wie Sie Anzeigenkampagnen erstellen und verwalten.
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
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '2392'
ht-degree: 0%
---
# Verwalten von Kampagnen

*Beta-Funktion*

Eine Kampagne ist die Hauptkomponente eines Anzeigennetzwerkkontos. Bei den meisten Kampagnentypen besteht sie aus einer Reihe von Anzeigengruppen oder Anzeigengruppen. Die Kampagneneinstellungen umfassen Kampagnenbudgetparameter, Anzeigenziele und optionale Tracking-Parameter für alle Anzeigen in der Kampagne. Tracking-Parameter auf Kampagnenebene überschreiben die Parameter auf Kontoebene, können jedoch auf niedrigerer Ebene überschrieben werden.

Nachdem Sie [ein Anzeigennetzwerkkonto über eine API-Verbindung zugänglich gemacht haben](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md) und Search, Social und Commerce die Kontodaten mit dem Anzeigennetzwerk synchronisiert haben, können Sie neue Kampagnen mit [unterstützten Kampagnentypen](/help/search-social-commerce/introduction/supported-inventory.md) erstellen. Sie können auch den Status von Kampagnen bearbeiten und ändern.

Einzelheiten zu den für die einzelnen Werbenetzwerke verfügbaren Funktionen finden Sie unter &quot;[Unterstützte Inventarisierung](/help/search-social-commerce/introduction/supported-inventory.md)&quot;.

## Über die Ansicht [!UICONTROL Campaigns] {#campaign-view-about}

Die Ansicht [!UICONTROL Manage] > [!UICONTROL Campaigns] listet alle Kampagnen in der gefilterten Ansicht für das ausgewählte Advertiser-Konto auf. Sie können eine Liste der Anzeigengruppen in der Kampagne öffnen, indem Sie auf den Kampagnennamen klicken.

Beim Hinzufügen und Bearbeiten von Kampagnendaten in den [!UICONTROL Campaigns] Ansichten überträgt Search, Social und Commerce die Datenänderungen sofort an das Werbenetzwerk. Search, Social und Commerce ruft außerdem die Daten zur Kampagnenstruktur ab und klickt täglich oder öfter auf Daten, wenn neue Kampagnen erkannt werden. Für alle synchronisierten Werbenetzwerke können Sie bei Bedarf auch Konten synchronisieren.

Search, Social und Commerce ruft Leistungsdaten stündlich von synchronisierten [!DNL Google Ads]- und [!DNL Microsoft Advertising]-Konten und täglich für andere synchronisierte Anzeigennetzwerkkonten ab.

### Verfügbare Aktionen

* [Erstellen einer Kampagne](#campaign-create)

* [Umbenennen einer Kampagne innerhalb der Zeile](#campaign-rename)

* [Kampagneneinstellungen bearbeiten](#campaign-edit)

* [Ändern des Status einer Kampagne in der Zeile](#campaign-status)

* [Zuweisen von Kampagnen zu einem Portfolio und Entfernen von Kampagnen aus einem Portfolio](#campaign-portfolio)

* [Zuweisen von Angebotsbeschränkungen zu Kampagnen und Aufheben der Zuweisung von Beschränkungen zu Kampagnen](#campaign-constraints)

* [Zielgruppeneinschränkungen Kampagnen zuweisen und die Zuweisung von Zielgruppeneinschränkungen zu Kampagnen aufheben](#campaign-target-constraints)

* [Zuweisen von Label-Klassifizierungen zu Kampagnen und Entfernen von Label-Klassifizierungen aus Kampagnen](#campaign-classifications)

* [Anzeigen eines Leistungsdiagramms in der Ansicht [!UICONTROL Campaigns]](#campaign-performance-graph)

* [Verlauf des Kampagnenbudgets anzeigen](#campaign-budget-history)

* [Verwalten von Datenansichtsberichten aus der Ansicht [!UICONTROL Campaigns]](#campaign-reports)

* [Kampagnendaten mit dem Werbenetzwerk synchronisieren](#campaign-sync)

## Erstellen einer Kampagne {#campaign-create}

>[!NOTE]
>
>* Bevor Sie eine Kampagne erstellen, [implementieren Sie Konversionsverfolgungstags](/help/search-social-commerce/tracking/conversion-tracking-about.md) auf den Web-Seiten des Werbetreibenden.
>* Um eine große Anzahl von Kampagnen gleichzeitig zu erstellen, verwenden Sie <!-- Not available in new UI as of 7/21: the [copy and paste feature](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/copy-paste.md) or--> [Campaign-Bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md).

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Klicken Sie auf **[!UICONTROL Create Campaign]**.

1. Geben Sie die Kampagneneinstellungen für [Baidu](/help/search-social-commerce/manage/campaigns/campaign-settings-baidu.md), [ChatGPT-Anzeigen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), [Google-Anzeigen](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md), [LY-Anzeigen](/help/search-social-commerce/manage/campaigns/campaign-settings-ly.md), [Microsoft-Advertising](/help/search-social-commerce/manage/campaigns/campaign-settings-microsoft.md) oder [Yandex](/help/search-social-commerce/manage/campaigns/campaign-settings-yandex.md) an.

1. Klicken Sie auf **[!UICONTROL Review and Save]**.

1. Klicken Sie ggf. auf ![Bearbeiten](/help/search-social-commerce/assets/edit-new.png "Bearbeiten") **[!UICONTROL Edit]** und ändern Sie die Kampagneneinstellungen.

1. Klicken Sie auf **[!UICONTROL Create]**.

Je nach Anzeigennetzwerk, in dem die Kampagne erstellt wurde, müssen Sie möglicherweise verknüpfte Anzeigengruppen und Anzeigen erstellen, bevor die Kampagne an das Anzeigennetzwerk gepusht wird.

## Umbenennen einer Kampagne {#campaign-rename}

Schnelles Umbenennen einer Kampagne, ohne die vollständigen Kampagneneinstellungen zu öffnen.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Halten Sie den Cursor über die Kampagnenzeile und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Rename]**.

1. Bearbeiten Sie den Namen und klicken Sie dann auf **[!UICONTROL Apply]**.

## Kampagneneinstellungen bearbeiten {#campaign-edit}

Sie können Einstellungen für einzelne Kampagnen bearbeiten. Sie können auch einige Felder für mehrere Kampagnen gleichzeitig bearbeiten, einschließlich einiger Kampagnendetails, Budgetoptionen und URL-Optionen, die für alle ausgewählten Kampagnen gelten.

>[!TIP]
>
>Mit <!-- Not available in new UI as of 7/21: the [copy and paste feature](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/copy-paste.md) or--> können Sie Daten auch stapelweise bearbeiten [Campaign-Bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md).

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Führen Sie einen der folgenden Schritte aus:

   * Halten Sie den Cursor über den Entitätsnamen und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Edit]**.

   * Aktivieren Sie das Kontrollkästchen Select neben der Kampagne. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Edit]**.

1. [Baidu](/help/search-social-commerce/manage/campaigns/campaign-settings-baidu.md), [ChatGPT-Anzeigen](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), [Google-Anzeigen](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md), [LY-Anzeigen](/help/search-social-commerce/manage/campaigns/campaign-settings-ly.md), <!-- [Meta Ads](/help/search-social-commerce/manage/campaigns/campaign-settings-meta.md), --> bearbeiten Kampagneneinstellungen für [Microsoft Advertising](/help/search-social-commerce/manage/campaigns/campaign-settings-microsoft.md) oder [Yandex](/help/search-social-commerce/manage/campaigns/campaign-settings-yandex.md).

1. Klicken Sie auf **[!UICONTROL Review and Save]**.

1. Klicken Sie ggf. auf ![Bearbeiten](/help/search-social-commerce/assets/edit-new.png "Bearbeiten") **[!UICONTROL Edit]** und ändern Sie die Kampagneneinstellungen.

1. Klicken Sie auf **[!UICONTROL Update]**.

Je nach Anzeigennetzwerk, in dem die Kampagne erstellt wurde, muss die Kampagne möglicherweise Anzeigengruppen und Anzeigen enthalten, bevor sie an das Anzeigennetzwerk gesendet wird.

## Ändern des Status einer Kampagne {#campaign-status}

Schnelles Ändern des Status einer Kampagne, ohne die vollständigen Kampagneneinstellungen zu öffnen.

Sie können jede aktive Kampagne in einem unterstützten Werbenetzwerk anhalten, um die Angebotsabgabe dafür zu deaktivieren. Sie können die Gebotsabgabe später fortsetzen, indem Sie den Status wieder in Aktiv ändern.

Sie können auch alle aktiven oder pausierten Kampagnen löschen (innerhalb von [!DNL ChatGPT Ads Manager] als „Archiv“ bezeichnet). Gelöschte oder archivierte Kampagnen werden aus dem Werbenetzwerk gelöscht oder archiviert. Sie sind weiterhin sichtbar, wenn Sie sie in den Datenfilter einbeziehen, können aber nicht geändert werden.

### Aktivieren oder Anhalten einer Kampagne

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Halten Sie den Cursor über die Kampagnenzeile und klicken Sie neben der Spalte [!UICONTROL Status] auf ![Bearbeiten](/help/search-social-commerce/assets/edit.png "Bearbeiten").

1. Status ändern:

   * Um eine pausierte Kampagne zu aktivieren, wählen Sie **[!UICONTROL Active]** aus.

   * Um eine aktive Kampagne anzuhalten, wählen Sie **[!UICONTROL Paused]** aus.

### Löschen oder Archivieren einer Kampagne

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Führen Sie einen der folgenden Schritte aus:

   * Halten Sie den Cursor über die Kampagnenzeile und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Delete]**.

   * Halten Sie den Cursor über die Kampagnenzeile und klicken Sie neben der Spalte [!UICONTROL Status] auf ![Bearbeiten](/help/search-social-commerce/assets/edit.png "Bearbeiten"). **[!UICONTROL Deleted]** auswählen.

## Zuweisen von Kampagnen zu einem Portfolio {#campaign-portfolio}

Durch die Zuweisung einer Kampagne zu einem optimierten Portfolio können Search, Social und Commerce Gebote, Kampagnenbudgets und Bid-Strategie-Ziele für Keywords und Anzeigen in der Kampagne optimieren. Sie können einem Portfolio über die Ansicht [!UICONTROL Campaigns] Kampagnen zuweisen, wenn Sie das Portfolio erstellen, oder indem Sie die Einstellungen eines Portfolios bearbeiten.

Nicht alle Kampagnentypen und Werbenetzwerke können optimiert werden. Zeigen Sie eine Liste der [unterstützten Kampagnentypen](/help/search-social-commerce/introduction/supported-inventory.md) an, die Sie in ein Portfolio aufnehmen können. Überprüfen Sie außerdem die [Optimierungsunterstützung für jede Kampagnen-Bid-Strategie](/help/search-social-commerce/manage/portfolios/portfolio-about.md#optimization-by-bid-strategy).

>[!NOTE]
>
>Jede Kampagne kann nur einem Portfolio zugewiesen werden. Wenn Sie eine Kampagne, die bereits mit einem anderen Portfolio verknüpft ist, einem neuen Portfolio zuweisen, wird diese aus dem ursprünglichen Portfolio entfernt.

### Zuweisen von Kampagnen zu einem vorhandenen Portfolio über die Ansicht [!UICONTROL Campaigns]

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Select aktiviert das Kontrollkästchen neben jeder Kampagne, die einem einzigen Portfolio zugewiesen werden soll.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **+[!UICONTROL Assign]** > **[!UICONTROL Existing Portfolio]** .

1. Select - das Portfolio.

1. Klicken Sie auf **[!UICONTROL Assign Now]**.

### Weisen Sie Kampagnen über die Ansicht [!UICONTROL Campaigns] einem neuen Portfolio zu

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Select : Aktivieren Sie das Kontrollkästchen neben jeder Kampagne, für die Sie das neue Portfolio erstellen möchten.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **+[!UICONTROL Assign]** > **[!UICONTROL New Portfolio]**.

1. Geben Sie im Bildschirm [!UICONTROL Create Portfolio] die Portfolioeinstellungen an.

   Die zuvor ausgewählten Kampagnen sind der Kampagne bereits zugewiesen. Optional können Sie die Kampagnenliste für das Portfolio bearbeiten.

   Weitere Informationen zu den Portfolioeinstellungen finden Sie im Optimierungshandbuch , das bei Search, Social und Commerce verfügbar ist.

1. Klicken Sie auf **[!UICONTROL Review and Save]**.

### Ändern von Kampagnenzuweisungen für ein Portfolio in der Ansicht [!UICONTROL Portfolios]

Wenn Sie eine Kampagne aus einem Portfolio entfernen, können Search, Social und Commerce die Gebote, Kampagnenbudgets und Bid-Strategieziele für diese Kampagne nicht optimieren.

Die Aktion wird im Änderungsverlauf des Portfolios protokolliert.

Weitere Informationen zur Optimierung finden Sie unter &quot;[Informationen zu Portfolios](/help/search-social-commerce/manage/portfolios/portfolio-about.md)&quot;.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Portfolios]**.

1. Aktivieren Sie das Kontrollkästchen Select neben dem Portfolio.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Edit]**.

1. Wechseln Sie in den Portfolioeinstellungen zum Abschnitt [!UICONTROL Assign Campaigns] und ändern Sie die Kampagnenzuweisungen.

   Weitere Informationen zu den Portfolioeinstellungen finden Sie im Optimierungshandbuch , das bei Search, Social und Commerce verfügbar ist.

1. Klicken Sie auf **[!UICONTROL Review and Save]**.

1. Überprüfen Sie die Einstellungen, nehmen Sie ggf. Änderungen vor und klicken Sie dann auf **[!UICONTROL Save]**.

## Zuweisungen von Angebotsbegrenzungen für Kampagnen verwalten {#campaign-constraints}

*Nicht verfügbar für[!DNL ChatGPT Ads]*

Jede Entität kann nur eine Einschränkung aufweisen. Beschränkungen werden von untergeordneten Entitäten übernommen, sodass Sie untergeordneten Entitäten keine Beschränkungen zuweisen müssen, es sei denn, Sie möchten die übernommenen Werte überschreiben.

Wenn Sie die Zuweisung einer Einschränkung aufheben, wird die Verknüpfung mit den Kontokomponenten und allen untergeordneten Komponenten entfernt, und es sind keine Berichtsdaten für die Einschränkung mehr für diese Komponenten verfügbar. Durch Aufheben der Zuweisung einer Einschränkung werden weder die Einschränkung noch die Kontokomponenten selbst gelöscht.

>[!NOTE]
>
>Aktive Einschränkungen beschränken die Gebotsabgabe nur für zugewiesene Gebotseinheiten in optimierten alten Portfolios auf Keyword-Ebene. Sie werden bei Gebotseinheiten ignoriert, die sich in aktiven Portfolios befinden, sich in hybriden Portfolios befinden oder nicht in Portfolios sind.

### Weisen Sie ausgewählten Kampagnen in der neuen Ansicht [!UICONTROL Campaigns] eine Angebotsbegrenzung zu

Eine einzelne Einschränkung kann einer oder mehreren Kampagnen zugewiesen werden.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Aktivieren Sie das Kontrollkästchen neben jeder Kampagne, der Sie eine einzelne Einschränkung zuweisen.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **+[!UICONTROL Assign]** > **[!UICONTROL Constraint]**.

1. Select - die Einschränkung.

1. Klicken Sie auf **[!UICONTROL Assign Now]**.

### Weisen Sie ausgewählten Suchangebotseinheiten aus den veralteten [!UICONTROL Campaigns] Ansichten eine Bid-Einschränkung zu

1. Wählen Sie in **[!UICONTROL Search, Social, & Commerce]> [!UICONTROL Campaigns] >[!UICONTROL Campaigns]** die Ansicht der Kontokomponente aus.

1. Aktivieren Sie das Kontrollkästchen neben jeder relevanten Zeile in Select.

   Tipps zum Auswählen mehrerer Zeilen finden Sie unter &quot;[Mehrere Zeilen in Select](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Klicken Sie in der Symbolleiste über der Datentabelle auf **[!UICONTROL More]** und anschließend auf **[!UICONTROL Assign]** > **[!UICONTROL Constraint]**.

1. Select : Die entsprechende Einschränkung.

1. (Optional) Geben Sie zusätzliche Details ein:

   1. Klicken Sie neben [!UICONTROL Additional Details] auf **[!UICONTROL Open]**, um die Details zu erweitern.

   1. Geben Sie eine optionale **[!UICONTROL Project Name]** und/oder eine optionale **[!UICONTROL Description]** ein.

1. Klicken Sie auf **[!UICONTROL Save]**.

### Entfernen von Angebotsbegrenzungen aus ausgewählten Kampagnen aus der neuen Ansicht [!UICONTROL Campaigns]

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Aktivieren Sie in Select das Kontrollkästchen neben jeder Kampagne, deren Zuweisung von Einschränkungen Sie aufheben möchten.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **-[!UICONTROL Unassign]** > **[!UICONTROL Constraint]**.

1. Klicken Sie auf **[!UICONTROL Confirm]**.

### Entfernen Sie Angebotsbegrenzungen aus Suchangebotseinheiten aus den alten [!UICONTROL Campaigns] Ansichten

>[!NOTE]
>
>Informationen zum Löschen einer Einschränkung, sodass sie für die zukünftige Verwendung nicht mehr verfügbar ist, finden Sie unter „Löschen von Einschränkungen für Suchangebotseinheiten“ im Kapitel „Optimierungshandbuch“ zu „Bid-Einschränkungen“, das in Search, Social und Commerce verfügbar ist.<!-- verify convention for referencing Optimization Guide here -->

1. Wählen Sie in **[!UICONTROL Search, Social, & Commerce]> [!UICONTROL Campaigns] >[!UICONTROL Campaigns]** die Ansicht der Kontokomponente aus.

1. Aktivieren Sie in Select das Kontrollkästchen neben jeder Komponente, aus der Sie die Einschränkung entfernen möchten.

   Tipps zum Auswählen mehrerer Zeilen finden Sie unter &quot;[Mehrere Zeilen in Select](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Klicken Sie in der Symbolleiste über der Datentabelle auf **[!UICONTROL More]** und anschließend auf **[!UICONTROL Unassign]** > **[!UICONTROL Constraint]**.

1. Wählen Sie im Bestätigungsdialogfeld **[!UICONTROL Yes, Unassign]** aus.

## Zielgruppen-Einschränkungszuweisungen für Kampagnen verwalten {#campaign-target-constraints}

*Nicht verfügbar für[!DNL ChatGPT Ads]*

### Ausgewählten Kampagnen in der neuen Ansicht [!UICONTROL Campaigns] eine Zielgruppeneinschränkung zuweisen

Sie können einer oder mehreren Kampagnen eine einzelne Zielgruppeneinschränkung zuweisen.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Aktivieren Sie das Kontrollkästchen neben jeder Kampagne, der Sie eine einzige Zielgruppeneinschränkung zuweisen.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **+[!UICONTROL Assign]** > **[!UICONTROL Target Constraint]**.

1. Select - die Einschränkung.

1. Klicken Sie auf **[!UICONTROL Assign Now]**.

### Entfernen von Zieleinschränkungen aus ausgewählten Kampagnen aus der neuen Ansicht [!UICONTROL Campaigns]

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Aktivieren Sie in Select das Kontrollkästchen neben jeder Kampagne, deren Zuweisung einer Zielgruppenbeschränkung Sie aufheben möchten.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **-[!UICONTROL Unassign]** > **[!UICONTROL Target Constraint]**.

1. Klicken Sie auf **[!UICONTROL Confirm]**.

## Zuweisen von Kennzeichnungsklassifizierungen zu Kampagnen {#campaign-classifications}

>[!NOTE]
>
>Beschriftungswerte werden von untergeordneten Entitäten übernommen. Geben Sie daher keine Werte für untergeordnete Entitäten ein, es sei denn, Sie möchten die übernommenen Werte überschreiben.

### Zuweisen von Classification-Werten zu Kampagnen

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Select : Aktivieren Sie das Kontrollkästchen neben jeder Kampagne, der Sie einen Titelwert zuweisen.

   Tipps zum Auswählen mehrerer Zeilen finden Sie unter &quot;[Mehrere Zeilen in Select](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **+[!UICONTROL Assign]** > **[!UICONTROL Label Classification]**.

1. Gehen Sie für jeden zutreffenden Classification-Wert wie folgt vor:

   1. Geben Sie in der Spalte **[!UICONTROL Classifications]** die Klassifizierung an:

      * Um eine vorhandene Klassifizierung zu verwenden, klicken Sie auf den Klassifizierungsnamen, um sie zu erweitern.

      * Um eine Klassifizierung zu erstellen, klicken Sie auf [!UICONTROL +] in der Spaltenüberschrift. Geben Sie im Eingabefeld den Klassifizierungsnamen ein und klicken Sie dann auf ![Speichern](/help/search-social-commerce/assets/save-checkmark.png "Speichern"), um die Klassifizierung sofort zu speichern. Um die neue Klassifizierung zu verwenden, klicken Sie auf den Klassifizierungsnamen, um sie zu erweitern.

        Der Name muss aus [ASCII-Zeichen 32-126](https://www.asciitable.com/) bestehen und die maximale Länge beträgt 27 Einzelbyte-Zeichen.

   1. Geben Sie in der Spalte **[!UICONTROL Value Name]** den Wert für die ausgewählte Klassifizierung an:

      * Um einen vorhandenen Wert zu verwenden, wählen Sie den Wert aus.

      * Um einen Wert zu erstellen, klicken Sie auf [!UICONTROL +] in der Spaltenüberschrift. Geben Sie im Eingabefeld den Wert ein und klicken Sie dann auf ![Speichern](/help/search-social-commerce/assets/save-checkmark.png "Speichern"), um den Wert sofort zu speichern und standardmäßig auszuwählen.

        Die maximale Länge beträgt 100 Zeichen und kann ASCII- und Nicht-ASCII-Zeichen enthalten.

1. Klicken Sie auf **+[!UICONTROL Assign Now]**.

### Entfernen von Kennzeichnungswerten aus Kampagnen

Das Entfernen eines Klassifizierungswerts entfernt die Verknüpfung mit der Kontokomponente und allen untergeordneten Komponenten. Berichtsdaten für den Classification-Wert sind für diese Komponenten nicht mehr verfügbar. Wenn Sie einen Klassifizierungswert entfernen, werden weder der Wert noch die Kontokomponenten gelöscht.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Aktivieren Sie in Select das Kontrollkästchen neben jeder Kampagne, aus der Sie einen Titelwert entfernen möchten.

   Tipps zum Auswählen mehrerer Zeilen finden Sie unter &quot;[Mehrere Zeilen in Select](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL Unassign]** > **[!UICONTROL Label Classification]**.

1. Aktivieren Sie in Select das Kontrollkästchen neben jedem Classification-Wert, der aus den ausgewählten Entitäten entfernt werden soll.

   Um alle zugewiesenen Werte auszuwählen, klicken Sie auf **[!UICONTROL Select All]**. Um die Auswahl aller zugewiesenen Werte aufzuheben, klicken Sie auf **[!UICONTROL Deselect All]**.

1. Klicken Sie auf **[!UICONTROL Unassign Selected]**.

## Anzeigen eines Leistungsdiagramms in der Ansicht [!UICONTROL Campaigns] {#campaign-performance-graph}

Öffnen und konfigurieren Sie ein Leistungsdiagramm mit bis zu drei Metriken insgesamt für alle Kampagnen in der Ansicht für den angegebenen Datumsbereich.

### Anzeigen eines Leistungsdiagramms

1. Klicken Sie über der Datentabelle auf ![Diagramme](/help/search-social-commerce/assets/charts.png "Diagramme").

1. (Optional) Geben Sie die Währung und bis zu drei Metriken an, die in das Diagramm aufgenommen werden sollen.

### Ausblenden eines sichtbaren Leistungsdiagramms

* Klicken Sie über der Datentabelle auf ![Diagramme](/help/search-social-commerce/assets/charts.png "Diagramme").

## Verlauf des Kampagnenbudgets anzeigen {#campaign-budget-history}

Der Budgetverlauf listet jede Änderung am Kampagnenbudget auf, einschließlich der Quelle der Änderung.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Halten Sie den Cursor über den Kampagnennamen und klicken Sie auf **[!UICONTROL ...]>[!UICONTROL Budget Change History]**.

## Verwalten von Datenansichtsberichten aus der Ansicht [!UICONTROL Campaigns] {#campaign-reports}

<!-- Wording??????  Filtered data reports? -->

Erstellen Sie einen Bericht, der die Datenzeilen für eine oder mehrere Kampagnen in der Ansicht [!UICONTROL Campaigns] enthält, und laden Sie dann den Bericht als Excel-Arbeitsblattdatei für Microsoft (XLXS-Format) herunter. Der Bericht enthält alle sichtbaren Spalten in der Ansicht.

Sie können jeden generierten Bericht löschen.

Siehe auch &quot;>* [(veraltete Benutzeroberfläche) Daten aus einer Kampagnenverwaltungsansicht herunterladen](/help/search-social-commerce/common-tasks/navigation-editing-selection/download.md)&quot; und &quot;[(veraltete Benutzeroberfläche) Löschen eines Leistungsdatenberichts oder einer Bulksheet-Datei aus dem Menü [!UICONTROL Downloads]](/help/search-social-commerce/common-tasks/navigation-editing-selection/download-delete-data.md)&quot;.

### Erstellen eines Berichts mit den gefilterten Datenzeilen

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Geben Sie die Kampagnen an, deren Daten Sie herunterladen möchten:

   * Um Daten für bestimmte Kampagnen herunterzuladen, aktivieren Sie die Kontrollkästchen neben den Kampagnen.

   * Um Daten für alle Kampagnen herunterzuladen, müssen Sie keine Kontrollkästchen aktivieren. Alle Kampagnen sind standardmäßig enthalten.

1. Klicken Sie in der Symbolleiste über der Datentabelle auf ![Bericht herunterladen](/help/search-social-commerce/assets/download.png "Bericht herunterladen") **[!UICONTROL Reports]**.

1. Geben Sie in den Einstellungen für [!UICONTROL Grid Reports] einen eindeutigen Berichtsnamen ein und klicken Sie dann auf **[!UICONTROL Generate]**.

   Standardmäßig heißt die Datei „campaign_YYYYMMDD_NNNN“, wobei „NNNN“ die sequenzielle Auftragsnummer ist (z. B. „campaign_20250402_1326„).

   Die Datei wird der Liste [!UICONTROL Recently Generated] hinzugefügt.

1. (Optional) Um die Datei nach deren Abschluss herunterzuladen, klicken Sie neben dem Dateinamen auf ![Herunterladen](/help/search-social-commerce/assets/download.png "Herunterladen").

   Die Datei wird nach dem üblichen Verfahren Ihres Browsers heruntergeladen.

### Herunterladen eines abgeschlossenen Berichts

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Klicken Sie in der Symbolleiste über der Datentabelle auf ![Bericht herunterladen](/help/search-social-commerce/assets/download.png "Bericht herunterladen") **[!UICONTROL Reports]**.

1. Klicken Sie in der Liste [!UICONTROL Recently Generated] im Dialogfeld [!UICONTROL Grid Reports] auf ![Herunterladen](/help/search-social-commerce/assets/download.png "Herunterladen") neben dem Dateinamen.

   Die Datei wird nach dem üblichen Verfahren Ihres Browsers heruntergeladen.

### Löschen eines abgeschlossenen Berichts

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]>[!UICONTROL Campaigns]**.

1. Klicken Sie in der Symbolleiste über der Datentabelle auf ![Bericht herunterladen](/help/search-social-commerce/assets/download.png "Bericht herunterladen") **[!UICONTROL Reports]**.

1. Klicken Sie in der Liste [!UICONTROL Recently Generated] im Dialogfeld [!UICONTROL Grid Reports] auf ![Löschen](/help/search-social-commerce/assets/delete-new.png "Löschen") neben dem Dateinamen.

## Kampagnendaten mit dem Werbenetzwerk synchronisieren {#campaign-sync}

Sie können auch [Daten für alle Kampagnen innerhalb eines Kontos synchronisieren](/help/search-social-commerce/manage/accounts/api-accounts/sync-api-accounts.md).

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Manage]** > **[!UICONTROL Campaigns]**.

1. Aktivieren Sie das Kontrollkästchen neben dem Namen jeder zu synchronisierenden Kampagne in Select.

1. Klicken Sie in der Symbolleiste für Massenaktionen auf **[!UICONTROL ... More Actions]** > **[!UICONTROL Sync]**.

Es kann eine Stunde oder länger dauern, bis der Vorgang abgeschlossen ist.

>[!MORELIKETHIS]
>
>* [Begrenzungen für Suchangebotseinheiten verwalten](/help/search-social-commerce/goals/constraints-manage.md)
>* [Einschränkungszuweisungen für Anzeigengruppen verwalten](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-constraints)
>* [Einschränkungszuweisungen für Schlüsselwörter verwalten](/help/search-social-commerce/manage/keywords/keyword-manage.md#keyword-constraints)
>* [Einschränkungszuweisungen für Platzierungen verwalten](/help/search-social-commerce/targeting/placement-manage.md#placement-constraints)
>* [(Ältere Benutzeroberfläche) Daten von einer Kampagnen-Management-Ansicht herunterladen](/help/search-social-commerce/common-tasks/navigation-editing-selection/download.md)
>* [(Alte Benutzeroberfläche) Löschen eines Leistungsdatenberichts oder einer Bulksheet-Datei aus dem Menü [!UICONTROL Downloads]](/help/search-social-commerce/common-tasks/navigation-editing-selection/download-delete-data.md)
>* [[!DNL Baidu] Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-baidu.md)
>* [[!DNL Google Ads] Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md)
>* [[!DNL LY Ads] Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-ly.md)
>* [[!DNL Microsoft Advertising] Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-microsoft.md)
>* [[!DNL Yandex] Kampagneneinstellungen](/help/search-social-commerce/manage/campaigns/campaign-settings-yandex.md)

<!-- >* [[!DNL Meta Ads] campaign settings](/help/search-social-commerce/manage/campaigns/campaign-settings-meta.md) -->
