---
title: Benutzerdefinierte Berichtsdaten in [!DNL Google Data Studio] verwenden
description: Erfahren Sie, wie Sie benutzerdefinierte Berichtsdaten von DSP an [!DNL Google Sheets] zur Verwendung in [!DNL Google Data Studio] senden.
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# Benutzerdefinierte Berichtsdaten in [!DNL Google Data Studio] verwenden

Sie können benutzerdefinierte Berichtsdaten für DSP an [!DNL Google Sheets] senden und den nativen [!DNL Google Sheets]-Connector in [!DNL Google Data Studio] verwenden, um Dashboards zu erstellen. DSP stellt die Berichtsdaten in einer Tabelle bereit. [!DNL Google Data Studio] liest die Tabelle, anstatt eine direkte Verbindung zu DSP herzustellen.

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

[!DNL Google Sheets] Ziele werden für [!UICONTROL Household Conversions] Berichte nicht unterstützt.

## Voraussetzungen

* Ein [!DNL Google Cloud]-Service-Konto mit einem gültigen JSON-Schlüssel und der Berechtigung zum Bearbeiten der Ziel-Tabelle. Siehe &quot;[!UICONTROL Google Sheets] Zieleinstellungen“ in &quot;[Berichtszieleinstellungen](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)&quot;.
* Eine vorhandene [!DNL Google Sheets] Tabelle und ein Arbeitsblatt für die Berichtsdaten.
* Zugriff auf [!DNL Google Data Studio] über ein [!DNL Google]-Konto, das die Tabelle lesen kann.

Verwenden Sie ein spezielles Arbeitsblatt für die DSP-Bereitstellung. Anreicherungsdaten und -formeln sollten in separaten Arbeitsblättern gespeichert werden. Außerdem sollten verschiedene Berichte nicht so konfiguriert werden, dass sie in dasselbe Arbeitsblatt geschrieben werden.

## Konfigurieren des Berichtsversands

1. Befolgen Sie das Verfahren in &quot;[Berichtsziel erstellen](/help/dsp/reports/report-destinations/report-destination-create.md)&quot;, um ein [!DNL Google Sheets]-Ziel mithilfe von **[!UICONTROL GCP Key (JSON content)]** für das Service-Konto zu erstellen. Siehe [Voraussetzungen für Anmeldeinformationen](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

1. Befolgen Sie das Verfahren in &quot;[Benutzerdefinierten Bericht erstellen](report-create.md)&quot;, um die Berichtsdaten zu konfigurieren und den Versand zu planen. Select **[!UICONTROL Google Sheets]** als **[!UICONTROL Destination Type]** wählen Sie das gespeicherte Ziel aus **[!UICONTROL GCP Key]** und geben Sie **[!UICONTROL Spreadsheet ID]** und **[!UICONTROL Sheet Name]** ein. Feldanforderungen finden Sie in den [Versandeinstellungen](report-settings.md).

1. Überprüfen Sie nach der Ausführung des Berichts, ob die erwarteten Daten in der Tabelle verfügbar sind.

Jeder Versand ersetzt die vorhandenen Berichtsdaten im Zielarbeitsblatt, anstatt neue Zeilen anzuhängen.

## Tabelle mit [!DNL Google Data Studio] verbinden

Um Dashboards und Visualisierungen in [!DNL Google Data Studio] zu erstellen, folgen Sie den Anweisungen von [!DNL Google] in &quot;[Mit Google-Blättern verbinden](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)&quot;, um [!DNL Google Data Studio] mit dem Arbeitsblatt zu verbinden, das in den Bereitstellungseinstellungen Ihres DSP-Berichts konfiguriert ist.

Überprüfen Sie vor dem Erstellen des Dashboards die bereitgestellte DSP-Ausgabe. Wenn Berichtsbeschreibungszeilen (z. B. ein Berichtsname oder ein Generierungszeitstempel) über den Spaltenüberschriften angezeigt werden, lassen Sie diese Zeilen außerhalb des Datenbereichs des Connectors. Vergewissern Sie sich, dass DSP-Daten und -Metriken in der Datenquelle korrekt interpretiert werden.

Die Generierung des DSP-Berichts und die Datenaktualität [!DNL Google Data Studio] sind getrennt. Ein DSP-Berichtsplan steuert, wann neue Daten an das Arbeitsblatt übermittelt werden. Er garantiert nicht, dass ein offenes Dashboard die neuen Daten sofort anzeigt.

## Fehlerbehebung

* **Das Ziel kann nicht gespeichert werden:** Überprüfen Sie die [Schlüsselanforderungen für das Service-Konto](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).
* **Das gespeicherte Ziel wird nicht aufgelistet:** Überprüfen Sie die [[!UICONTROL GCP Key] Einstellungen](report-settings.md#google-sheets-delivery) auf Kontoanforderungen und Anweisungen zum Aktualisieren der Liste.
* **Die Kalkulationstabelle wird nicht aktualisiert:** Überprüfen Sie den Berichtsstatus, die Kalkulationstabellen-ID und den genauen Namen des Arbeitsblatts. Überprüfen Sie, ob das Arbeitsblatt noch vorhanden ist und ob das Dienstkonto weiterhin über die Berechtigung zum Bearbeiten des Arbeitsblatts verfügt. Wenn Sie immer noch nicht die erwarteten Daten erhalten, wenden Sie sich an Ihr Adobe Account Team.
* **Das Dashboard zeigt ältere Daten an:** Überprüfen Sie die neuesten Daten in der Tabelle, bevor Sie die Einstellungen für die Aktualität der Datenquelle in [!DNL Google Data Studio] überprüfen.
* **Datumsangaben oder Metriken haben falsche Feldtypen:** Überprüfen Sie die Quellwerte und Feldtypen in [!DNL Google Data Studio]. Die Spaltennamen und die Reihenfolge des Berichts müssen mit der Datenquelle des Dashboards konsistent sein.
* **Änderungen am Service-Konto-Schlüssel:** Befolgen Sie die Anweisungen in &quot;[Berichtsziel bearbeiten](/help/dsp/reports/report-destinations/report-destination-edit.md)&quot; unter Verwendung der [aktualisierten Anmeldeinformationen](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

>[!MORELIKETHIS]
>
>* &quot;[Über benutzerdefinierte Berichte](report-about.md)&quot;
>* &quot;[Benutzerdefinierte Berichteinstellungen](report-settings.md)&quot;
>* &quot;[Über Berichtsziele](/help/dsp/reports/report-destinations/report-destination-about.md)&quot;
>* &quot;[Berichtszieleinstellungen](/help/dsp/reports/report-destinations/report-destination-settings.md)&quot;
