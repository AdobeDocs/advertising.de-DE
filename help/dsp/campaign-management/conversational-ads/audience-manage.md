---
title: Benutzerdefinierte Zielgruppen für [!DNL ChatGPT Ads] verwalten
description: Erfahren Sie, wie Sie Zielgruppen von Kundenlisten für ChatGPT Ads-Kampagnen erstellen und löschen.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 0%
---
# Benutzerdefinierte Zielgruppen für [!DNL ChatGPT Ads] verwalten

*Beta-Funktion*

Erstellen Sie benutzerdefinierte Zielgruppen aus Kundenlisten, um Personen in Ihren [!DNL ChatGPT Ads]-Kampagnen anzusprechen oder auszuschließen. Diese Zielgruppen gehören zum ausgewählten [Conversational Ad-Konto](account-manage.md) und werden getrennt von Ihren regulären DSP-Zielgruppen verwaltet.

Die Ansicht [!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences] listet den Status, die Anzahl der übereinstimmenden Benutzer, die Beschreibung und die Zielgruppen-ID jeder Zielgruppe auf. Die Anzahl der übereinstimmenden Benutzer wird als Bereiche angezeigt, nicht als die Anzahl der hochgeladenen Kennungen.

## Erstellen einer benutzerdefinierten Zielgruppe {#audience-create}

Eine Zielgruppe kann nach ihrer Erstellung nicht mehr bearbeitet werden. Um eine andere Kundenliste zu verwenden, erstellen Sie eine neue Audience und aktualisieren Sie die Zielgruppe der [Kampagne](campaign-manage.md#campaign-settings).

### Zielgruppendatei vorbereiten

Verwenden Sie eine nicht leere CSV- oder TXT-Datei mit bis zu 500 MB. Zu den unterstützten Kennungen gehören unformatierte oder SHA-256-gehashte E-Mail-Adressen und Telefonnummern sowie unformatierte Android Advertising IDs (GAIDs).

* **CSV:** Enthält Kopfzeilen, die die Daten in jeder Spalte identifizieren. Unterstützte Kopfzeilen sind `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` und `gaid`.

* **TXT:** enthält eine Kennung pro Zeile. Sie wählen den Kennungstyp aus, wenn Sie die Datei hochladen.

### Hochladen der Liste und Erstellen der Audience

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü auf **[!UICONTROL Audiences]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie auf **[!UICONTROL Create audience]**.

1. Geben Sie eine **[!UICONTROL Audience name]** und eine optionale **[!UICONTROL Description]** ein.

1. Für **[!UICONTROL Audience file]** klicken Sie auf **[!UICONTROL Choose file]**, suchen und wählen Sie dann die Datei aus.

1. (Nur TXT-Dateien) Select die **[!UICONTROL Identifier type]**: *E-Mail*, *Telefon*, *Android-Werbe-ID (GAID)*, *gehashte E-Mail (SHA-256)* oder *gehashte Telefonnummer (SHA-256)*.

1. Lesen Sie die verknüpften Datenschutzrichtlinien und wählen Sie **[!UICONTROL I agree to these privacy policies.]** aus.

1. Klicken Sie auf **[!UICONTROL Create audience]**.

Die Verarbeitung kann einige Zeit in Anspruch nehmen. Klicken Sie auf **[!UICONTROL Refresh]**, um den Status und die Anzahl der übereinstimmenden Benutzer der Zielgruppe zu aktualisieren. Wenn die Erstellung länger dauert als üblich, überprüfen Sie die Liste nach einigen Minuten erneut, bevor Sie versuchen, die Zielgruppe erneut zu erstellen.

### Verwenden einer Audience in einer Kampagne {#audience-eligibility}

Die Felder [!UICONTROL Include audience] und [!UICONTROL Exclude audience] in den [Kampagneneinstellungen](campaign-manage.md#campaign-settings) verwenden:

* **Einbeziehung:** Die Zielgruppe muss bereit sein und mindestens 25.000 übereinstimmende Benutzer haben.

* **Ausschluss:** Die Zielgruppe muss bereit sein, es gibt jedoch keine Mindestanzahl übereinstimmender Benutzer.

Zielgruppen, die noch verarbeitet werden, bei denen die Verarbeitung fehlgeschlagen ist oder für die keine passenden Benutzer gefunden wurden, können nicht ausgewählt werden. Es ist nicht möglich, dieselbe Zielgruppe gleichzeitig ein- und auszuschließen.

## Löschen einer benutzerdefinierten Zielgruppe {#audience-delete}

Durch das Löschen einer Zielgruppe wird sie in [!DNL OpenAI] archiviert. Man kann diese Aktion nicht rückgängig machen.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Conversational Ads Beta]**.

1. Klicken Sie im Untermenü auf **[!UICONTROL Audiences]**.

1. Wählen Sie oben rechts einen Advertiser und ein [!DNL ChatGPT Ads]-Konto aus.

1. Klicken Sie in der Spalte **[!UICONTROL Actions]** für die Zielgruppe auf **[!UICONTROL ...]>[!UICONTROL Delete]**.

1. Klicken Sie in der Bestätigungsnachricht auf **[!UICONTROL Delete audience]**.

>[!MORELIKETHIS]
>
>* [Über [!DNL ChatGPT Ads] in DSP](about.md)
>* [Konversative Anzeigenkampagnen verwalten](campaign-manage.md)
>* [Konversative Werbekonten verwalten](account-manage.md)
