---
title: Über Berichtsziele
description: Erfahren Sie mehr über die Verwaltung von Versandspeicherorten für Ihre benutzerdefinierten Berichte.
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# Über Berichtsziele

Sie können Versandspeicherorte namens *[!DNL report destinations]* für Ihre benutzerdefinierten Berichte erstellen und verwalten. Nachdem Sie die Berichtsziele konfiguriert haben, können Sie jeden Ihrer benutzerdefinierten Berichte so einrichten, dass er an einen oder mehrere Standorte eines einzelnen Zieltyps gesendet wird. Nachdem Sie einen Bericht gespeichert haben, können Sie den Zieltyp nicht mehr ändern.

## Verfügbar [!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP-SSL (in der Betaversion)
* [!DNL Google Sheets]: Das gespeicherte Ziel enthält Anmeldedaten für Service-Konten. Jeder Bericht gibt seine Zieltabelle und sein Arbeitsblatt separat an, und das Berichtsformular akzeptiert eine aktive Zielgruppe. Informationen zur Verwendung der bereitgestellten Daten in [!DNL Google Data Studio] Dashboards finden Sie unter &quot;[Verwenden benutzerdefinierter Berichtsdaten in Google Data Studio](/help/dsp/reports/report-google-data-studio.md)&quot;.
* SFTP

>[!NOTE]
>
> Sie können Ihre benutzerdefinierten Berichte auch an E-Mail-Empfänger senden, für die kein gespeichertes Berichtsziel erforderlich ist. Sie können in den Berichtseinstellungen E-Mail-Empfänger anstelle gespeicherter Ziele angeben.

## Die Ansicht [!UICONTROL Report Destinations]

Die Ansicht [!UICONTROL Report Destinations] zeigt alle Ihre vorhandenen Ziele und die Anzahl der mit jedem verknüpften Berichte an. Sie können die Liste nach Zieltyp filtern.

Sie können in dieser Ansicht neue Ziele erstellen und vorhandene Ziele bearbeiten und löschen.

>[!NOTE]
>
>Durch die Aktualisierung der Anmeldeinformationen für Ihre vorhandenen Berichtsziele wird die Berichtsbereitstellung nicht unterbrochen, solange die Anmeldeinformationen gültig sind.

![Berichtsziele](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [Berichtsziel erstellen](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Einstellungen für Berichtsziele](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [Eine [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md) bearbeiten
>* [Berichtsziel löschen](/help/dsp/reports/report-destinations/report-destination-delete.md)
