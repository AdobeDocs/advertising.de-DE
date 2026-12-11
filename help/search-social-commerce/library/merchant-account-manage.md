---
title: Händlercenter-Konten verwalten
description: Erfahren Sie, wie Sie Kontodetails für Google Merchant Center- und Microsoft Merchant Center-Konten erstellen und verwalten.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 0%
---
# Händlercenter-Konten verwalten

Search, Social und Commerce können Produktdaten für die [!DNL Google Merchant Center]- und [!DNL Microsoft Merchant Center]-Konten eines Werbetreibenden jeden Tag herunterladen und anzeigen. Um direkt mit Produktdaten in Search, Social und Commerce zu arbeiten, erstellen Sie einen entsprechenden Kontodatensatz mit den Kontozugriffsinformationen und aktiviertem Zugriff.

Um Merchant Center-Konten anzuzeigen, benötigen Sie die Berechtigung [!UICONTROL View Products]. Zum Erstellen, Bearbeiten oder erneuten Authentifizieren von Konten benötigen Sie die Berechtigung [!UICONTROL Edit Products].

## Über die Registerkarte [!UICONTROL Accounts] {#account-view-about}

In [!UICONTROL Library] > [!UICONTROL Products] werden auf der Registerkarte [!UICONTROL Accounts] Ihre Merchant-Center-Konten aufgelistet. Auf dieser Registerkarte können Sie Kontodetails erstellen und bearbeiten. Die Registerkarte [!UICONTROL Products] enthält Produktdaten.

### Verfügbare Aktionen

* [Details zum Händlerkonto erstellen](#create-merchant-account)

* [Details zum Händlerkonto bearbeiten](#edit-merchant-account)

* [Erneutes Authentifizieren eines Händlerkontos](#reauthenticate)

* [Aktivieren oder Deaktivieren des Zugriffs auf ein Händlerkonto](#enable-disable-merchant-account)

## Details zum Händlerkonto erstellen {#create-merchant-account}

Um Produktdaten für ein Händlerkonto abzurufen, erstellen Sie einen entsprechenden Kontodatensatz und ermöglichen Sie den Zugriff auf das Konto.

>[!NOTE]
>
>Um ein tatsächliches Konto im Händlernetzwerk zu erstellen, gehen Sie auf die Website des Netzwerks.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Library]>[!UICONTROL Products]** und dann auf die Registerkarte **[!UICONTROL Accounts]**.

1. Klicken Sie auf **[!UICONTROL Create Account]** oder **[!UICONTROL +]**.

   Die angezeigte Schaltfläche hängt von Ihrer Browser-Breite ab.

1. Select **[!UICONTROL Google Merchant Center]** oder **[!UICONTROL Bing Merchant Center]** (für [!DNL Microsoft Merchant Center]), und klicken Sie dann auf **[!UICONTROL Next]**.

1. Schließen Sie auf der Registerkarte [!UICONTROL Authenticate] die Anmeldung im Popup-Fenster mit den Anmeldedaten des Werbetreibenden ab und gewähren Sie dem angeforderten Konto Zugriff.

   Der Setup-Bildschirm wird automatisch aktualisiert und zeigt [!UICONTROL Authentication Successful] an, wenn die Authentifizierung erfolgreich war. Wenn Sie das Anmeldefenster erneut öffnen müssen, klicken Sie auf **[!UICONTROL Open login again]**. Wenn Ihr Browser das Fenster blockiert, bearbeiten Sie Ihre Browser-Einstellungen, um Popups für die Site zuzulassen.

1. Klicken Sie auf **[!UICONTROL Next]**.

1. Geben Sie auf der Registerkarte [!UICONTROL Create Account] die [Einstellungen für das Händlerkonto](#merchant-account-settings) an, einschließlich des Kontonamens und der Store-ID. **[!UICONTROL EF Account Type]** auf **[!UICONTROL Enabled]** belassen, um Produktdaten abzurufen.

1. Klicken Sie auf **[!UICONTROL Save]**.

   Produktdaten sind nach der nächsten täglichen Synchronisation verfügbar.

## Details zum Händlerkonto bearbeiten {#edit-merchant-account}

Um den Kontonamen zu ändern, den Zugriff zu aktivieren oder zu deaktivieren oder die Verbindung zu aktualisieren, bearbeiten Sie die Kontodetails. Sie können jeweils nur ein Händlerkonto bearbeiten.

>[!NOTE]
>
>Um ein tatsächliches Konto im Händlernetzwerk zu bearbeiten, gehen Sie auf die Website des Netzwerks.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Library]>[!UICONTROL Products]** und dann auf die Registerkarte **[!UICONTROL Accounts]**.

1. Select das Konto auf eine der folgenden Arten:

   * Aktivieren Sie das Kontrollkästchen neben dem Kontonamen und klicken Sie dann in der Symbolleiste für Massenaktionen auf **[!UICONTROL Edit]**.

   * Halten Sie den Cursor über den Kontonamen, klicken Sie auf **[!UICONTROL ...]** und dann auf **[!UICONTROL Edit]**.

1. Bearbeiten Sie auf der Registerkarte [!UICONTROL Account Details] die [Einstellungen für Händlerkonten](#merchant-account-settings).

   Sie können die Produktquelle, Store-ID oder Zeitzone für ein vorhandenes Konto nicht ändern.

1. Klicken Sie auf **[!UICONTROL Save]**.

## Erneutes Authentifizieren eines Händlerkontos {#reauthenticate}

Um die Verbindung zu aktualisieren oder die Berechtigungen zu aktualisieren, authentifizieren Sie das Konto erneut.

1. [Öffnen Sie die Einstellungen des Händlerkontos zur Bearbeitung](#edit-merchant-account).

1. Klicken Sie in [!UICONTROL Account Authentication] auf der Registerkarte [!UICONTROL Account Details] auf **[!UICONTROL Re authenticate]**.

1. Schließen Sie die Anmeldung im Popup-Fenster ab und gewähren Sie dem angeforderten Konto Zugriff.

   Nach erfolgreicher Authentifizierung werden die neuen Anmeldeinformationen gespeichert.

1. Wenn Sie auch den Kontonamen oder den aktivierten Status geändert haben, klicken Sie auf **[!UICONTROL Save]**, um diese Änderungen zu speichern.

## Aktivieren oder Deaktivieren des Zugriffs auf ein Händlerkonto {#enable-disable-merchant-account}

Wenn Sie ein Händlerkonto deaktivieren, meldet sich Search, Social und Commerce nicht beim Konto an und ruft daher keine aktualisierten Produktdaten ab. Daten, die während der Aktivierung des Kontos erfasst wurden, werden weiterhin gespeichert und vorhandene Anzeigen, die mit Produktdaten erstellt wurden, werden nicht gemäß den Einstellungen für Feed-Vorlagen und Feed-Daten aktualisiert, angehalten oder gelöscht. Später können Sie das Konto aktivieren, um das Abrufen der Produktdaten fortzusetzen.

1. [Öffnen Sie die Einstellungen des Händlerkontos zur Bearbeitung](#edit-merchant-account).

1. Aktivieren oder deaktivieren Sie in [!UICONTROL Account Synchronization and Management] auf der Registerkarte [!UICONTROL Account Details] **[!UICONTROL Account Enabled]**.

1. Klicken Sie auf **[!UICONTROL Save]**.

## Einstellungen des Händlerkontos {#merchant-account-settings}

### Registerkarte [!UICONTROL Create Account]

*Nur neue Konten*

**[!UICONTROL Account Name]:** (Erforderlich) Der Name, der für das Konto in Search, Social und Commerce angezeigt wird.

**[!UICONTROL Store ID]:** (Erforderlich) Die ID des Kontos oder Stores des Merchant Centers.

**[!UICONTROL EF Account Type]:** Gibt an, ob Search, Social und Commerce auf das Konto zugreifen:

* *[!UICONTROL Enabled]* (Standard): Search, Social und Commerce können sich beim Konto anmelden, um Produktdaten abzurufen.

* *[!UICONTROL Disabled]:* Search, Social und Commerce melden sich nicht beim Konto an und rufen keine aktualisierten Produktdaten ab.

**[!UICONTROL Time Zone]:** Die Zeitzone des Kontos. Die Zeitzone des Advertisers wird standardmäßig ausgewählt, wenn eine entsprechende Zeitzone verfügbar ist. Sie können den Wert für ein vorhandenes Konto nicht ändern.

### Registerkarte [!UICONTROL Account Details]

Nur *vorhandene Konten*

**[!UICONTROL Account Name]:** Der für das Konto in Search, Social und Commerce angezeigte Name.

**[!UICONTROL Store ID]:** (Schreibgeschützt) Die ID des Kontos oder Stores des Merchant Centers.

**[!UICONTROL Time Zone]:** (Schreibgeschützt) Die Zeitzone des Kontos.

**[!UICONTROL Account Enabled]:** Ob Search, Social und Commerce auf das Konto zugreifen, um Produktdaten abzurufen.

**[!UICONTROL Re authenticate]:** Verwenden Sie , um die Verbindung zu aktualisieren oder Berechtigungen zu aktualisieren.

>[!MORELIKETHIS]
>
>* [Über Werbenetzwerkkonten](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [Implementieren [!DNL Google Ads] von Einkaufskampagnen](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [Implementieren [!DNL Microsoft Advertising] von Einkaufskampagnen](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
