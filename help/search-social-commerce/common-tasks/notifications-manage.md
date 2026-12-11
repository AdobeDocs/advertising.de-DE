---
title: (Neue Benutzeroberfläche) Verwalten von Benachrichtigungen
description: Erfahren Sie, wie Sie Search-, Social- und Commerce-Benachrichtigungen, einschließlich Push-Benachrichtigungen und die Web-Anwendung des Benachrichtigungszentrums, anzeigen, konfigurieren und verwalten.
feature: Search Notifications
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 4a019b9f-6dd0-5c07-a60f-b60f67fd80d0
    internal-label: Search Notifications
source-git-commit: 7b46bf223330ae551a3e33a643137402a816ccc9
workflow-type: tm+mt
source-wordcount: '1760'
ht-degree: 0%
---
# (Neue Benutzeroberfläche) Verwalten von Benachrichtigungen

*Beta-Funktion*

Sie können Ihre Benachrichtigungseinstellungen so konfigurieren, dass verschiedene Arten von Warnhinweisen abonniert oder abbestellt werden. Sie haben folgende Möglichkeiten, um Ihre Benachrichtigungen anzuzeigen:

* Im Bedienfeld [!UICONTROL Notifications], das oben rechts unter ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen") verfügbar ist. Im Bedienfeld können Sie die Liste filtern, Ihre Benachrichtigungseinstellungen bearbeiten oder [!UICONTROL Notification Center] öffnen.

* Von [!UICONTROL Notification Center], das in einem separaten Fenster außerhalb von Search, Social und Commerce geöffnet wird. Um [!UICONTROL Notification Center] im Bedienfeld [!UICONTROL Notifications] zu öffnen, klicken Sie auf **[!UICONTROL View All]**.

* Von einer [!UICONTROL Notification Center]-Web-Anwendung, die [!UICONTROL Notification Center] in einem separaten Fenster außerhalb von Search, Social und Commerce öffnet.

  Die Anwendung lädt schneller als die normale Browser-Version und wird automatisch aktualisiert. Sie können die Anwendung installieren und mit dem App Manager des Browsers verwalten.

* Von Push-Benachrichtigungen an Ihren Browser.

  Wenn Sie Push-Benachrichtigungen aktivieren, werden sie gemäß den Benachrichtigungskonventionen des Browsers angezeigt.

Sie können Ihre Benachrichtigungen anzeigen, Benachrichtigungen als gelesen oder ungelesen markieren und Benachrichtigungen löschen.

>[!NOTE]
>
>E-Mail-Benachrichtigungen werden auch gesendet, wenn sich das Authentifizierungs-Token eines [!DNL Meta Ads]-Kontos dem Ablauf nähert und die automatische Token-Erweiterung fehlschlägt. Diese Benachrichtigungen verwenden nicht die unten beschriebenen Benachrichtigungseinstellungen. Weitere Informationen finden Sie unter &quot;[Meta-Token-Erweiterung und Ablaufbenachrichtigungen](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#meta-token-expiration)&quot;.

## Benachrichtigungstypen

* **[!UICONTROL Notices]**: Versionshinweise, Ausfallzeiten und andere Hinweise zur Änderungsverwaltung.

* **[!UICONTROL Recommendations]**: Es wurden Möglichkeiten identifiziert, die Leistung zu verbessern, Best Practices zu implementieren usw.

* **[!UICONTROL Warnings]**: Probleme, die Aufmerksamkeit erfordern, aber für die Optimierung oder Verwaltung nicht entscheidend sind.

* **[!UICONTROL Issues]**: Kritische Probleme, die sofortiges Eingreifen erfordern. Benachrichtigungen zu Fehlern bei der Kontoautorisierung sind enthalten.

## Benachrichtigungskategorien

<!-- Update info, and update links to files for new UI once they're available-->

* [!UICONTROL Campaign Management]

  * **[!UICONTROL Bulksheets]**: Benachrichtigungen, dass ein [Bulksheet-Vorgang](/help/search-social-commerce/set-up/bulksheets/about.md) abgeschlossen wurde oder fehlgeschlagen ist.<!-- Update link once file for new UI available-->

  * **[!UICONTROL Manager Account Missing]**: Benachrichtigungen, dass in Search, Social und Commerce die Anmeldeinformationen für ein [Ad-Netzwerkmanager-Konto](/help/search-social-commerce/set-up/manager-account-manage.md) fehlen, die für die korrekte Einrichtung kritischer Funktionen erforderlich sind.<!-- Moving to Campaign Management > Setup Errors at some point -->

  * **[!UICONTROL UI Actions]**: Benachrichtigungen, dass Ihre im Hintergrund ausgeführten Aufträge abgeschlossen wurden oder fehlgeschlagen sind. Zu den Vorgangstypen gehören [Bulksheet-Aufträge](/help/search-social-commerce/set-up/bulksheets/about.md)<!-- Update link once file for new UI available-->, Massenbearbeitungs-Aufträge innerhalb der Datentabelle oder über die Symbolleiste, Entitätszuweisungs-Aufträge oder andere Aktionen in der Benutzeroberfläche (z. B. Synchronisieren mit Werbenetzwerken, Einfügen von Zeilen oder Umbenennen von Entitäten). Zu den Entitätszuweisungen gehören das Zuweisen oder Aufheben der Zuweisung eines [Kennzeichnungswerts](/help/search-social-commerce/set-up/label-classifications-manage.md) zu einer Entität, das Zuweisen einer Kampagne zu einem Portfolio und das [Zuweisen oder Aufheben der Zuweisung einer Bid-Einschränkung zu einer Entität](/help/search-social-commerce/goals/constraints-manage.md).

  * [!UICONTROL Data Upload]

    * **[!UICONTROL Direct File Upload]**: Benachrichtigungen, dass eine Kontodatendatei hochgeladen wurde oder ein Hochladen von Kontodaten fehlgeschlagen ist, über den [manuellen Upload von Kontodaten](/help/search-social-commerce/manage/accounts/data-upload-accounts/upload-account-data.md). <!-- Verify description-->

    * **[!UICONTROL File Upload to Cloud Storage]**: Benachrichtigungen, dass eine Kontodatendatei hochgeladen wurde oder ein Hochladen von Kontodaten fehlgeschlagen ist, über das Hochladen von [Kontodaten in einen [!DNL Amazon] [!DNL S3]-Bucket](/help/search-social-commerce/manage/accounts/data-upload-accounts/upload-account-data.md#data-upload-s3). <!-- Verify description-->

  * [!UICONTROL Network Errors]

    * **[!UICONTROL Account Auth Error]**: Benachrichtigungen, dass Search, Social und Commerce aufgrund ungültiger Anmeldeinformationen oder eines ungültigen oder abgelaufenen Autorisierungs-Tokens nicht auf ein [Anzeigen-Netzwerkkonto](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md) zugreifen konnten.

    * **[!UICONTROL Account Missing]**: Benachrichtigungen, dass in Search, Social und Commerce die Anmeldeinformationen für ein [Anzeigennetzwerkkonto](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md) fehlen.

    * **[!UICONTROL Manager Account Auth Error]**: Benachrichtigungen, dass Search, Social und Commerce aufgrund ungültiger Anmeldeinformationen oder eines ungültigen oder abgelaufenen Autorisierungstokens nicht mit einem [Ad Network Manager-Konto](/help/search-social-commerce/set-up/manager-account-manage.md) synchronisiert werden konnte.<!-- Update link once file for new UI available-->

* [!UICONTROL Insights & Reports]

  * **[!UICONTROL Advertising Insights]**: Benachrichtigungen, dass [an [!DNL Advertising Insight]](/help/search-social-commerce/reports/insights.md) abgeschlossen wurde oder fehlgeschlagen ist.

  * **[!UICONTROL Custom Alerts]**: Benachrichtigungen, dass [Warnhinweisinstanzen](/help/search-social-commerce/common-tasks/alerts-manage.md) für eine Warnhinweisvorlage ausgelöst wurden.

  * **[!UICONTROL Spreadsheet Feeds]**: Benachrichtigungen, dass ein [Tabellenfeed](/help/search-social-commerce/reports/spreadsheet-feeds-manage.md) abgeschlossen wurde oder fehlgeschlagen ist.

  * [!UICONTROL Reports]

    * **[!UICONTROL Grid Reports]**: Benachrichtigungen, dass ein Datenansichtsbericht aus einer bestimmten Ansicht (wie der Inhalt der Datentabelle in der [!UICONTROL Camapigns]-Ansicht) abgeschlossen wurde oder fehlgeschlagen ist.

    * **[!UICONTROL Reports]**: Benachrichtigungen, dass ein [benutzerdefinierter oder geplanter Bericht](/help/search-social-commerce/reports/management/report-manage.md) abgeschlossen wurde oder fehlgeschlagen ist.

  * [!UICONTROL Portfolio Management]

    * **[!UICONTROL Intraday Optimization]**: Benachrichtigungen, wenn die Intraday-Optimierung deaktiviert ist.

    * **[!UICONTROL Simulation Report]**: Benachrichtigungen zu [Simulationsvorgängen](/help/search-social-commerce/plan/simulations/simulation-about.md).

    * [!UICONTROL Objective & Conversion Configuration]

      * **[!UICONTROL Auto Assign Campaign Conversion Goal - Advertiser Level]**: Benachrichtigungen auf Advertiser-Ebene über die erfolgreiche und fehlgeschlagene automatische Zuweisung von Kampagnen-Konversionszielen.

      * **[!UICONTROL Auto Assign Campaign Conversion Goal - Portfolio Level]**: Benachrichtigungen auf Portfolioebene über die erfolgreiche und fehlgeschlagene automatische Zuweisung von Kampagnenkonversionszielen.

    * [!UICONTROL Portfolios]

      * **[!UICONTROL Portfolio Bulksheet Diagnostic Report]**: Benachrichtigungen über [Portfolio-Massenbearbeitungs-Aufträge über Bulksheets](/help/search-social-commerce/manage/portfolios/portfolio-bulksheets.md).

      * **[!UICONTROL Portfolio Settings]**: Benachrichtigungen zu [Änderungen der Portfolioeinstellungen](/help/search-social-commerce/manage/portfolios/portfolio-settings.md).

<!--

In Campaign Management:

  * [!UICONTROL Setup Errors]

    * **[!UICONTROL Adobe Analytics Tracking Setup Error]**: Notifications that an account-level landing page suffix is incorrect due to missing or incorrect [AMO ID (`s_kwcid` parameter)](/help/integrations/analytics/ids.md).
  
    * **[!UICONTROL Manager Account Missing]**: Notifications that Search, Social, & Commerce is missing the credentials for an [ad network manager account](/help/search-social-commerce/set-up/manager-account-manage.md), which are required for the correct setup of critical functions.

-->

<!--
* [!UICONTROL Optimization]

  * **[!UICONTROL Accuracy]**: Notifications when a portfolio's model accuracy deviates [by how much?] from expectations.
-->

## Verfügbare Aktionen

* [Anzeigen von Benachrichtigungen](#notification-view)

* [Benachrichtigungseinstellungen bearbeiten](#notification-edit)

* [Benachrichtigungen als gelesen oder ungelesen markieren](#notification-mark-read-unread)

* [Löschen einer Benachrichtigung](#notification-delete)

* [Push-Benachrichtigungen aktivieren und deaktivieren](#notification-push-enable-disable)

* [Installieren und Deinstallieren der [!UICONTROL Notification Center]-Webanwendung](#notification-app-install-uninstall)

## Anzeigen von Benachrichtigungen {#notification-view}

Wenn Sie [Benachrichtigungen](#notification-edit) über Fehler bei der Kontoauthentifizierung, ausgelöste benutzerdefinierte Warnhinweise und generierte [!UICONTROL Advertising Insights] abonniert haben, können Sie Ihre Benachrichtigungen entweder im [!UICONTROL Notifications]-Bedienfeld oder in [!UICONTROL Notification Center] anzeigen.

### Anzeigen von Benachrichtigungen im Bedienfeld [!UICONTROL Notifications]

1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen").

1. (Optional) Führen Sie einen der folgenden Schritte aus:

   * Um die Details einer Benachrichtigung anzuzeigen, klicken Sie auf den Namen der Benachrichtigung.

     In einigen Benachrichtigungen kann der Abschnitt [!UICONTROL Action Recommended] einen Link enthalten, der eine gefilterte Ansicht der betroffenen oder verantwortlichen Entitäten öffnet.

   * Um eine Benachrichtigung als *gelesen* oder *ungelesen* zu markieren, halten Sie den Cursor über dem Namen des Warnhinweises und klicken Sie auf ![Als gelesen oder ungelesen markieren](/help/search-social-commerce/assets/notifications-read-unread.png "Als gelesen oder ungelesen markieren").

     Benachrichtigungen, die als *Lesen* gekennzeichnet sind, haben einen helleren Text, bleiben aber verfügbar, bis Sie sie löschen.

     ![Benachrichtigungen mit Lesezugriff und ungelesenen Benachrichtigungen](/help/search-social-commerce/assets/notifications-read-vs-unread.png "Benachrichtigungen mit Lesezugriff und ungelesenen Benachrichtigungen")

   * Um Ihre Abonnementeinstellungen für den Benachrichtigungstyp zu ändern, klicken Sie auf ![Einstellungen](/help/search-social-commerce/assets/settings-nc.png "Einstellungen") neben der Benachrichtigung, ändern Sie Ihre Einstellungen und klicken Sie dann auf **[!UICONTROL Save]**.

   * Um eine Benachrichtigung zu löschen, klicken Sie neben der Benachrichtigung auf ![Löschen](/help/search-social-commerce/assets/delete.png "Löschen").

   * Um [!UICONTROL Notification Center] zu öffnen, klicken Sie auf **[!UICONTROL View All]**.

### Benachrichtigungen in [!UICONTROL Notification Center] anzeigen

1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen").

1. Klicken Sie auf **[!UICONTROL View All]**.

1. (Optional) Um Ihre Benachrichtigungen nach Typ zu filtern, klicken Sie auf *[!UICONTROL Notices], [!UICONTROL Recommendations], [!UICONTROL Warnings] oder[!UICONTROL Issues]*.

1. (Optional) Führen Sie einen der folgenden Schritte aus:

   * Um die Details einer Benachrichtigung anzuzeigen, klicken Sie auf den Namen der Benachrichtigung.

     In einigen Benachrichtigungen kann der Abschnitt [!UICONTROL Action Recommended] einen Link enthalten, der eine gefilterte Ansicht der betroffenen oder verantwortlichen Entitäten öffnet.

   * Um eine Benachrichtigung als *gelesen* oder *ungelesen* zu markieren, halten Sie den Cursor über dem Namen des Warnhinweises und klicken Sie auf ![Als gelesen oder ungelesen markieren](/help/search-social-commerce/assets/notifications-read-unread.png "Als gelesen oder ungelesen markieren").

     Benachrichtigungen, die als *Lesen* gekennzeichnet sind, haben einen helleren Text, bleiben aber verfügbar, bis Sie sie löschen.

   * Um Ihre Abonnementeinstellungen für den Benachrichtigungstyp zu ändern, klicken Sie auf ![Einstellungen](/help/search-social-commerce/assets/settings-nc.png "Einstellungen") neben der Benachrichtigung, ändern Sie Ihre Einstellungen und klicken Sie dann auf **[!UICONTROL Save]**.

   * Um eine Benachrichtigung zu löschen, klicken Sie neben der Benachrichtigung auf ![Löschen](/help/search-social-commerce/assets/delete.png "Löschen").

## Benachrichtigungseinstellungen bearbeiten {#notification-edit}

Sie können wahlweise E-Mail- und Web-Benachrichtigungen zu Fehlern bei der Kontoauthentifizierung, alle Ihre ausgelösten benutzerdefinierten Warnhinweise und den Abschluss der von Ihnen generierten [!UICONTROL Advertising Insights] abonnieren oder das Abonnement stornieren.

1. Öffnen Sie die Benachrichtigungseinstellungen auf eine der folgenden Arten:

   * Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen"), um das Bedienfeld [!UICONTROL Notifications] zu öffnen. Klicken Sie oben rechts auf ![Einstellungen](/help/search-social-commerce/assets/settings-nc.png "Einstellungen").

   * Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen"), klicken Sie auf **[!UICONTROL View All]**, um [!UICONTROL Notification Center] zu öffnen, und klicken Sie dann im linken Menü auf ![Einstellungen](/help/search-social-commerce/assets/settings-nc.png "Einstellungen").

1. Ändern Sie Ihre Einstellungen für jede der oben aufgeführten Benachrichtigungskategorien:

   * Um Benachrichtigungen zu abonnieren oder zu kündigen, verschieben Sie den Schieberegler in die Spalte [!UICONTROL Subscribe]:

     * Um das Abonnement aller Benachrichtigungstypen zu kündigen, bewegen Sie den Schieberegler nach links (deaktiviert).

     * Um einen oder mehrere Benachrichtigungstypen zu abonnieren, bewegen Sie den Schieberegler nach rechts (aktiviert).

   * (Wenn [!UICONTROL Subscribe] aktiviert ist) Um E-Mail-Benachrichtigungen zu abonnieren, aktivieren Sie das Kontrollkästchen in der Spalte **[!UICONTROL Email]**.

   * (Wenn [!UICONTROL Subscribe] deaktiviert ist) Um Web-Benachrichtigungen in Search, Social und Commerce sowie Push-Benachrichtigungen zu abonnieren, wenn sie für den Browser aktiviert sind, aktivieren Sie das Kontrollkästchen in der Spalte **[!UICONTROL Web]**.

     Web-Benachrichtigungen werden nur bereitgestellt, wenn Sie [Push-Benachrichtigungen](#notification-push-enable-disable) für Ihren Browser aktivieren.

1. Klicken Sie auf **[!UICONTROL Save]**.

## Benachrichtigungen als gelesen oder ungelesen markieren {#notification-mark-read-unread}

Wenn Sie eine Benachrichtigung als *gelesen* oder *ungelesen* markieren, ändert sich die Anzahl der ungelesenen Benachrichtigungen, die im Link [!UICONTROL Notifications] oben auf jeder Seite angegeben sind (z. B. das Symbol ![Benachrichtigungen mit dem Zähler für ungelesene Benachrichtigungen](/help/search-social-commerce/assets/notifications-unread.png "Benachrichtigungssymbol mit dem Zähler für ungelesene Benachrichtigungen")).

Benachrichtigungen, die als *Lesen* gekennzeichnet sind, haben einen helleren Text, bleiben aber verfügbar, bis Sie sie löschen.

![Benachrichtigungen mit Lesezugriff und ungelesenen Benachrichtigungen](/help/search-social-commerce/assets/notifications-read-vs-unread.png "Benachrichtigungen mit Lesezugriff und ungelesenen Benachrichtigungen")

1. [Öffnen Sie den Benachrichtigungsbereich oder das Benachrichtigungszentrum](#notification-view).

1. Führen Sie einen der folgenden Schritte aus:

   * Halten Sie für eine einzelne Benachrichtigung den Cursor über den Namen des Warnhinweises und klicken Sie auf ![Als gelesen oder ungelesen markieren](/help/search-social-commerce/assets/notifications-read-unread.png "Als gelesen oder ungelesen markieren").

   * Um alle Benachrichtigungen als gelesen zu markieren, klicken Sie auf **[!UICONTROL Mark all as read]**.

## Löschen einer Benachrichtigung {#notification-delete}

### Löschen einer Benachrichtigung im Bedienfeld [!UICONTROL Notifications]

1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen").

1. Klicken Sie neben der Benachrichtigung auf ![Löschen](/help/search-social-commerce/assets/delete.png "Löschen").

### Benachrichtigung in [!UICONTROL Notification Center] löschen

1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen").

1. Klicken Sie auf **[!UICONTROL View All]**.

1. (Optional) Um Ihre Benachrichtigungen nach Typ zu filtern, klicken Sie auf *[!UICONTROL Notices]*, *[!UICONTROL Recommendations]*, *[!UICONTROL Warnings]* oder *[!UICONTROL Issues]*.

1. Klicken Sie neben der Benachrichtigung auf ![Löschen](/help/search-social-commerce/assets/delete.png "Löschen").

## Push-Benachrichtigungen aktivieren und deaktivieren {#notification-push-enable-disable}

Sie können Benachrichtigungen in Search, Social und Commerce aktivieren, wo sie gemäß den Benachrichtigungskonventionen des Browsers angezeigt werden. Auf Geräten, die [!DNL Microsoft Windows] verwenden, werden Benachrichtigungen unten rechts im Bildschirm angezeigt (Taskleiste). Auf [!DNL Apple Mac] Geräten werden Benachrichtigungen im rechten Menü angezeigt.

Push-Benachrichtigungen sind in den folgenden Browsern verfügbar:

* [!DNL Google Chrome] 40 und höher

* [!DNL Microsoft Edge] 17 und höher

* [!DNL Mozilla Firefox] 44 und höher

Sie können Push-Benachrichtigungen gemäß dem Standardverfahren des Browsers deaktivieren.

### Push-Benachrichtigungen aktivieren

1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen").

1. Klicken Sie auf **[!UICONTROL View All]**.

1. Klicken Sie unten rechts auf ![Push-Benachrichtigungen aktivieren](/help/search-social-commerce/assets/notifications-push.png "Push-Benachrichtigungen aktivieren").

1. Klicken Sie in der Bestätigungsnachricht auf **[!UICONTROL Enable]**.

1. Konfigurieren Sie den Browser so, dass Benachrichtigungen von [!UICONTROL Notification Center] um `https://alert-center-ui-na.efrontier.com` zugelassen werden.

   Die standardmäßigen Benachrichtigungseinstellungen variieren je nach Browser. Möglicherweise wird Ihnen entweder a) automatisch die Option zum Zulassen von Benachrichtigungen von [!UICONTROL Notification Center] angezeigt oder b) Sie müssen die Benachrichtigungseinstellungen manuell verwalten. In [!DNL Microsoft Edge] können Sie beispielsweise Benachrichtigungen von [!UICONTROL Notification Center] in der Browser-Symbolleiste aus zulassen. Weitere Informationen finden Sie in den Anweisungen in der Browser-Hilfe.

   ![Verwalten der Benachrichtigungseinstellungen in Microsoft Edge](/help/search-social-commerce/assets/notifications-blocked-dialog.png "Verwalten der Benachrichtigungseinstellungen in Microsoft Edge")

1. Aktivieren Sie in Ihren [Benachrichtigungseinstellungen](#notification-edit) [!UICONTROL Web] Benachrichtigungen für die Warnhinweistypen, die gepusht werden sollen.

### Push-Benachrichtigungen deaktivieren

Entfernen Sie Benachrichtigungen aus `https://alert-center-ui-na.efrontier.com` im Benachrichtigungs-Manager des Browsers. In [!DNL Google Chrome] können Sie beispielsweise Benachrichtigungen von bestimmten Websites unter `chrome://settings/content/notifications` entfernen oder blockieren.

Weitere Informationen finden Sie in den Anweisungen in der Browser-Hilfe.

## Installieren und Deinstallieren der [!UICONTROL Notification Center]-Webanwendung {#notification-app-install-uninstall}

Sie können Benachrichtigungen außerhalb Ihres Browsers empfangen und verwalten, indem Sie eine [!UICONTROL Notification Center]-Webanwendung installieren. Die Anwendung sieht genauso aus und hat dieselben Funktionen wie [!UICONTROL Notification Center] in Search, Social und Commerce. Die Anwendung ist verfügbar für [!DNL Google Chrome] 40 und höher oder [!DNL Microsoft Edge] 17 und höher.

Nachdem Sie die Anwendung [!UICONTROL Notification Center] installiert haben, wird sie automatisch im Anwendungs-Manager des Browsers aktiviert und als separates Fenster geladen, dessen Layout dynamisch auf der Grundlage der Fenstergröße angeordnet wird. Sie können die Anwendung über den Anwendungs-Manager des Browsers öffnen und schließen oder an die Taskleiste oder das Dock des Betriebssystems anheften. Die Anwendung wird automatisch aktualisiert.

![Benachrichtigungszentrum-Symbol in Microsoft Windows-Taskleiste](/help/search-social-commerce/assets/windows-taskbar.png "Benachrichtigungszentrum-Symbol in Microsoft Windows-Taskleiste")

Sie können die Anwendung im Anwendungs-Manager des Browsers deaktivieren oder deinstallieren. Weitere Informationen zum Verwalten von Web-Anwendungen finden Sie in der Browser-Hilfe.

### [!UICONTROL Notification Center]-Webanwendung für [!DNL Google Chrome] installieren

1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen").

1. Klicken Sie auf **[!UICONTROL View All]**.

1. Klicken Sie unten rechts auf ![Benachrichtigungszentrum-Web-App installieren](/help/search-social-commerce/assets/notifications-install-app.png "Benachrichtigungszentrum-Web-App installieren").

1. Klicken Sie in der Bestätigungsnachricht auf **[!UICONTROL Add]**.

1. In der Install App? Nachricht, klicken Sie auf **[!UICONTROL Install]**.

### [!UICONTROL Notification Center]-Webanwendung für [!DNL Microsoft Edge] installieren

* Innerhalb von Search, Social und Commerce:

  1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benachrichtigungen](/help/search-social-commerce/assets/notifications.png "Benachrichtigungen").

  1. Klicken Sie auf **[!UICONTROL View All]**.

  1. Klicken Sie unten rechts auf ![Benachrichtigungszentrum-Web-App installieren](/help/search-social-commerce/assets/notifications-install-app.png "Benachrichtigungszentrum-Web-App installieren").

  1. Klicken Sie in der Bestätigungsnachricht auf **[!UICONTROL Add]**.

  1. Klicken Sie in der App-Nachricht [!UICONTROL Install Notification Center] auf **[!UICONTROL Install]**.

* Vom [!DNL Edge]-Hauptmenü:

  1. Klicken Sie in der Browser-Symbolleiste auf **…** > **[!UICONTROL Apps]** > **[!UICONTROL Install Notification Center]**.

  1. Klicken Sie in der App-Nachricht [!UICONTROL Install Notification Center] auf **[!UICONTROL Install]**.

### Webanwendung [!UICONTROL Notification Center] für [!DNL Google Chrome] deinstallieren

* Gehen Sie in [!DNL Chrome] zu `chrome://apps`, klicken Sie mit der rechten Maustaste auf **[!UICONTROL notification-center]** und klicken Sie dann auf **[!UICONTROL Remove from Chrome]**.

### Webanwendung [!UICONTROL Notification Center] für [!DNL Microsoft Edge] deinstallieren

1. Klicken Sie in der Browser-Symbolleiste [!DNL Edge] auf **…** > **[!UICONTROL Apps]** > **[!UICONTROL Manage apps]**. Gehen Sie alternativ zu `edge://apps`.

1. Klicken Sie mit der rechten Maustaste auf **[!UICONTROL Notification Center]** und klicken Sie auf **[!UICONTROL Uninstall]**.
