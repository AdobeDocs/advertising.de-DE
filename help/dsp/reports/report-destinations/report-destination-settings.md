---
title: Berichtszieleinstellungen
description: Sehen Sie sich die für Ihre Berichtsziele erforderlichen Details an, aufgeschlüsselt nach Zieltyp.
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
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
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# Berichtszieleinstellungen

Die für Ziele ohne E-Mail-Berichte erforderlichen Details variieren je nach Zieltyp.

>[!NOTE]
>
> Sie können Ihre benutzerdefinierten Berichte auch an E-Mail-Empfänger senden, für die kein gespeichertes Berichtsziel erforderlich ist. Sie können in den Berichtseinstellungen E-Mail-Empfänger anstelle gespeicherter Ziele angeben.

## [!UICONTROL FTP]

**[!UICONTROL Name]:** Ein Name, der Ihnen bei der Identifizierung des Ziels hilft.

**[!UICONTROL Server]:** Der Hostname für den Server.

**[!UICONTROL Port]:** Die auf dem Server zu verwendende Port-Nummer. Der Standardwert lautet *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Der Benutzername für die Anmeldung beim Server.

**[!UICONTROL Password]:** Das Kennwort für die Anmeldung beim Server.

**[!UICONTROL Path (Optional)]:** Der Serverpfad, in den die Dateien hochgeladen werden.

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]:** Ein Name, der Ihnen bei der Identifizierung des Ziels hilft.

**[!UICONTROL Server]:** Der Hostname für den Server.

**[!UICONTROL Port]:** Die auf dem Server zu verwendende Port-Nummer. Der Standardwert lautet *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Der Benutzername für die Anmeldung beim Server.

**[!UICONTROL Password]:** Das Kennwort für die Anmeldung beim Server.

**[!UICONTROL Path (Optional)]:** Der Serverpfad, in den die Dateien hochgeladen werden.

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]:** Ein Name, der Ihnen bei der Identifizierung des Ziels hilft.

**[!UICONTROL GCP Key (JSON content)]:** Der vollständige Inhalt des JSON-Schlüssels für das [!DNL Google Cloud]-Service-Konto, das für die Berichtsbereitstellung verwendet wird, kein Dateiname oder Pfad. Der Schlüssel muss ein gültiger Service-Kontoschlüssel sein, den [!DNL Google] akzeptiert. Beim Speichern des Ziels validiert DSP den Schlüssel mit [!DNL Google], prüft jedoch nicht den Zugriff auf die Zieltabelle oder das Arbeitsblatt des Berichts.

Erweitern Sie **[!UICONTROL How to create a GCP key]**, um Anweisungen zum Aktivieren von [!DNL Google Sheets API] zu erhalten, erstellen Sie ein Service-Konto, laden Sie seinen JSON-Schlüssel herunter und geben Sie die Tabelle mit dem Service-Konto als *[!UICONTROL Editor]* frei.

Geben Sie jedes Ziel-Arbeitsblatt für die E-Mail-Adresse des Service-Kontos frei, für die der `client_email`-Wert im JSON-Schlüssel ist, und gewähren Sie die Berechtigung zur Bearbeitung. Wenn Sie den Schlüssel durch Anmeldeinformationen für ein anderes Service-Konto ersetzen, gewähren Sie dem neuen Service-Konto Zugriff auf alle Tabellen, die von verknüpften Berichten verwendet werden.

Wenn der Schlüssel abgelehnt wird, überprüfen Sie, ob der JSON-Inhalt vollständig ist, und fragen Sie Ihren [!DNL Google Cloud]-Administrator, ob der Schlüssel deaktiviert, gelöscht oder widerrufen wurde. Wenn die [!DNL Google]-Verifizierung das Zeitlimit überschreitet oder nicht verfügbar ist, versuchen Sie erneut, zu speichern.

>[!IMPORTANT]
>
>Der JSON-Schlüssel enthält private Anmeldeinformationen. Schließen Sie sie nicht in Berichte, Tabellen oder Screenshots ein.

Das -Ziel speichert nur die Anmeldeinformationen. Geben Sie die Zieltabelle und das Arbeitsblatt in den [Berichteinstellungen](/help/dsp/reports/report-settings.md#google-sheets-delivery) an. Den vollständigen Workflow für die Verwendung der bereitgestellten Daten in [!DNL Google Data Studio] Dashboards finden Sie unter &quot;[Verwenden benutzerdefinierter Berichtsdaten in Google Data Studio](/help/dsp/reports/report-google-data-studio.md)&quot;.

## [!UICONTROL S3]

**[!UICONTROL Name]:** Ein Name, der Ihnen bei der Identifizierung des Ziels hilft.

**[!UICONTROL S3 Bucket URL]:** Der vollständige Pfad zum Ordner auf dem [!DNL Amazon Simple Storage Service] (S3)-Bucket, in den der Bericht hochgeladen wird. Beispiel: `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]:** Die Zugriffsschlüssel-ID für den ([!DNL Amazon S3]) Bucket (bereitgestellt von [!DNL Amazon]).

**[!UICONTROL Secret Access Key]:** Der geheime Zugriffsschlüssel für den ([!DNL Amazon S3]) Bucket (bereitgestellt von [!DNL Amazon]).

## [!UICONTROL SFTP]

**[!UICONTROL Name]:** Ein Name, der Ihnen bei der Identifizierung des Ziels hilft.

**[!UICONTROL Server]:** Der Hostname für den Server.

**[!UICONTROL Port]:** Die auf dem Server zu verwendende Port-Nummer. Der Standardwert lautet *[!UICONTROL 21]*.

**[!UICONTROL Username]:** Der Benutzername für die Anmeldung beim Server.

**[!UICONTROL Password]:** Das Kennwort für die Anmeldung beim Server.

**[!UICONTROL Path (Optional)]:** Der Serverpfad, in den die Dateien hochgeladen werden.

>[!MORELIKETHIS]
>
>* [Über Berichtsziele](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Berichtsziel erstellen](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Eine [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md) bearbeiten
>* [Berichtsziel löschen](/help/dsp/reports/report-destinations/report-destination-delete.md)
