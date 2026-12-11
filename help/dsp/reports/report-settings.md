---
title: Benutzerdefinierte Berichtseinstellungen
description: Siehe Beschreibungen der benutzerdefinierten Berichtseinstellungen.
feature: DSP Custom Reports
exl-id: 0e9e4332-3c10-44b0-b315-691b22dfb3c7
TQID: 'https://experienceleague.adobe.com/4b95Ua1HlD3KnjH0A4ZWIxvFAouU3bxJWrVysM5xnUU'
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
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: b792aa75283898f7cc82d69d43559af628b99883
workflow-type: tm+mt
source-wordcount: '1709'
ht-degree: 0%
---
# Benutzerdefinierte Berichtseinstellungen

**[!UICONTROL Name]:** Der Berichtsname. Die maximale Länge beträgt 180 Zeichen.

**[!UICONTROL Report Type]:** Der Berichtstyp: *[!UICONTROL Custom]* (der die meisten verfügbaren Optionen umfasst), *[!UICONTROL Billing]*, *[!UICONTROL Conversion]*, *[!UICONTROL Device]*, *[!UICONTROL Frequency (by Impression)]*, *[!UICONTROL Frequency (by App/Site)]*, *[!UICONTROL Geo]*, *[!UICONTROL Margin]*, *[!UICONTROL Media Performance]*, *[!UICONTROL Segment]*, *[!UICONTROL Site]*, *[!UICONTROL Household Reach & Frequency]*, *[!UICONTROL Household Conversions]*, **, *[!UICONTROL Path Length]* oder *[!UICONTROL Time to Conversion]*.

## [!UICONTROL Report Range] Abschnitt

In diesem Abschnitt werden die Daten festgelegt, die im Bericht enthalten sind. Informationen zum Einrichten von Datumsangaben für den Berichtsplan finden Sie im Abschnitt &quot;[!UICONTROL Report run schedule]&quot;.

**[!UICONTROL Timezone]:** Die Zeitzone für das Reporting.

**[!UICONTROL Observe Daylight Savings Time]:** Berücksichtigt die Sommerzeit in den gemeldeten Zeiten.

**Bereich:** Der Datumsbereich, für den Daten generiert werden sollen. Die Anzahl der verfügbaren Tage variiert je nach Bericht und den ausgewählten Dimensionen. Eine Option auswählen:

* **[!UICONTROL Previous Calendar Week]:** Enthält Daten für die vorherige Kalenderwoche.

* **[!UICONTROL Previous Calendar Month]:** Enthält Daten für den vorherigen Kalendermonat.

* **[!UICONTROL Custom Range]:** Enthält Daten zwischen bestimmten Anfangs- und Enddaten. Um Daten über den Vortag zu melden, wählen Sie **[!UICONTROL Present]** aus.

## [!UICONTROL Report Run schedule] Abschnitt

In diesem Abschnitt werden die Daten festgelegt, an denen der Bericht ausgeführt wird. Informationen zum Einrichten der Datumsangaben, für die Berichtsdaten einbezogen werden sollen, finden Sie im Abschnitt &quot;[!UICONTROL Report range]&quot;.

**\[Zeitplan\]:** Zeitpunkt der Berichterstellung:

* *[!UICONTROL Immediately]*: Fügt den Bericht sofort der Berichtswarteschlange hinzu.

  >[!NOTE]
  >
  >Sie können auch [jederzeit einen benutzerdefinierten Bericht ausführen](report-run-now.md) in der Ansicht [!UICONTROL Reports].

* *[!UICONTROL On]\&lt;Date\>:* Führt den Bericht an einem bestimmten Datum (bis 09:00 Uhr) in der Zeitzone des Kontos aus.

* *[!UICONTROL Recurring]:* Führt den Bericht nach einem Zeitplan während eines bestimmten Zeitraums aus.

  * **\[Zeitplan\]:** Wie oft der Bericht ausgeführt wird:

    * *täglich*, um den Bericht alle N Tage auszuführen. Wenn der Bericht beispielsweise alle zwei Wochen (14 Tage) ausgeführt werden soll, wählen Sie diese Option und geben Sie **14** ein.

    * *Wöchentlich*, um den Bericht an bestimmten Wochentagen auszuführen. Wenn Sie beispielsweise den Bericht jeden Montag und Freitag ausführen möchten, wählen Sie diese Option aus und aktivieren Sie die Kontrollkästchen neben **Montag** und **Freitag**.

    * *Monatlich*, um den Bericht an einem bestimmten numerischen Tag des Monats von 1 bis 30 auszuführen. Wenn Sie z. B. den Bericht am ersten Tag jedes Monats ausführen, wählen Sie diese Option und geben Sie **1** ein.

  * **Von**: Das erste Datum, an dem der Bericht ausgeführt werden kann. Je nach angegebenem Zeitplan kann die erste Berichtsinstanz nach diesem Datum auftreten.

  * **Bis**: Das Ablaufdatum des Berichts, das bis zu vier Kalendermonate entfernt sein kann. Bevor ein Bericht abläuft, erhalten alle angegebenen E-Mail-Ziele sieben Tage und einen Tag vor dem Ablaufdatum einen E-Mail-Warnhinweis. Um den Bericht länger zu halten, ändern Sie dieses Datum.

## [!UICONTROL Apply Filters] Abschnitt

**[!UICONTROL Filter by]:** (Optional) Zusätzliche Dimensionen, nach denen die Daten gefiltert werden sollen, unabhängig davon, ob die Dimensionen als Spalten im Bericht enthalten sind oder nicht. Die verfügbaren Filter variieren je nach Berichtstyp und können Folgendes umfassen: *[!UICONTROL Account]*, *[!UICONTROL Ad Type]*, *[!UICONTROL Ads]*, *[!UICONTROL Advertiser]*, *[!UICONTROL Campaign]*, *[!UICONTROL Country]*, *[!UICONTROL Deal]*, *[!UICONTROL Package]*, *[!UICONTROL Placement]*, *[!UICONTROL Traffic Type]*, *[!UICONTROL Video]* und *[!UICONTROL Video Duration]*.

<!--
 Add when available:
*[!UICONTROL Deal ID]*, *[!UICONTROL Deal List]*, 
-->

Gehen Sie wie folgt vor, um einen oder mehrere Filter anzuwenden:

* Select eine Dimension, wählen Sie den Operator (*ist gleich* oder *ist nicht gleich*) aus und wählen Sie dann den entsprechenden Wert aus. Um beispielsweise Daten nur für Vorablaufanzeigen zurückzugeben, geben Sie &quot;[!UICONTROL Ad Type equals Preroll]&quot; an.
* (Optional) Fügen Sie dem Filter zusätzliche Kriterien hinzu.
* (Optional) Fügen Sie zusätzliche Filter hinzu, die jeweils ein oder mehrere Kriterien aufweisen.

\* *[!UICONTROL Account]* ist nur für die folgenden Berichtstypen verfügbar, wenn Ihre Organisation für [kontenübergreifendes Reporting](report-about.md#cross-account-reporting) konfiguriert ist: [!UICONTROL Custom], [!UICONTROL Site], [!UICONTROL Segment], [!UICONTROL Geo], [!UICONTROL Device], [!UICONTROL Frequency (by Impression)] und [!UICONTROL Conversion]. Wenden Sie sich an Ihr Adobe-Account-Team , um weitere Informationen zu kontenübergreifenden Berichten zu erhalten.

**[!UICONTROL Include data from Adobe Advertising SSC]:** ([!UICONTROL Path to Conversion], [!UICONTROL Path Length] und [!UICONTROL Time to Conversion] Berichte) Enthält Daten zu Klicks auf Suchanzeigen aus angegebenen Advertising Search-, Social- und Commerce-Kampagnen. Bei Auswahl dieser Option:

1. Select verwendet das Konto für Suche, Social Media und Commerce mit dem Filter **Filtern nach[!UICONTROL SSC Account]**.

1. Select erstellt die Kampagnen mit dem Filter **Filtern nach[!UICONTROL SSC Campaign]**.

   Um mehrere Kampagnen auszuwählen, klicken Sie für die zweite und die folgenden Kampagnen auf **[!UICONTROL Add Criteria]**.

## [!UICONTROL Build Your Report] Abschnitt

**[!UICONTROL Select To Add As Report Headers]:** Die Datenspalten oder Kopfzeilen, die in den Bericht aufgenommen werden sollen. Um eine Spalte hinzuzufügen, erweitern Sie die Kategorie und aktivieren Sie das Kontrollkästchen neben dem Spaltennamen. Die verfügbaren Spalten variieren je nach Bericht, und alle nicht verfügbaren Metriken sind deaktiviert. Die verfügbaren Datenkategorien können Folgendes umfassen:

* [!UICONTROL Dimensions]

  >[!NOTE]
  >
  > Die Berichte [!UICONTROL Household Reach & Frequency] und [!UICONTROL Path to Conversion] können nur eine Dimension enthalten.
  > Die Berichte [!UICONTROL Path Length] und [!UICONTROL Time to Conversion] enthalten keine Dimensionen.

* [!UICONTROL Metrics]

  >[!NOTE]
  >
  >Der Bericht [!UICONTROL Household Reach & Frequency] kann entweder Überschneidungsmetriken oder Nicht-Überschneidungsmetriken enthalten, aber nicht beides.

* [!UICONTROL Conversion Metrics] (sortiert nach Advertiser)

* [!UICONTROL Custom Goals] (sortiert nach Advertiser)

Beschreibungen zu allen Optionen finden Sie unter &quot;[Verfügbare Berichtsspalten](report-columns.md)&quot;.

**[!UICONTROL Drag to Re-Order Report Headers Below]:** Die Reihenfolge der Spaltenüberschriften. Sie können eine beliebige Spalte per Drag-and-Drop verschieben, um die Reihenfolge anzupassen.

**[!UICONTROL Format]:** Ob ein Bericht im Format *[!UICONTROL CSV]* (kommagetrennte Werte) oder *[!UICONTROL Tab]* (tabulatorgetrennte Werte) generiert werden soll.

**[!UICONTROL Headers]:** Gibt an, ob *[!UICONTROL Include]* oder *[!UICONTROL Do Not Include]* Spaltenüberschriften verwendet werden sollen.

## [!UICONTROL Multi-Touch Conversion Options] Abschnitt

**[!UICONTROL Attribution Rule Settings]:** Die Einstellungen variieren je nach Berichtstyp:

* **\[Attributionstyp\]:** ([!UICONTROL Household Conversion] Berichte mit [!UICONTROL Conversion Metrics] oder [!UICONTROL Custom Goals] Spalten) Im Bericht, wie Konversionsdaten in einer Reihe von Ereignissen zugeordnet werden, die zu einer Konversion führen:

  * *[!UICONTROL Unique]:* (Standard) Zählt, wie oft ein Dimensionswert (z. B. ein Gerät oder eine Platzierung) auf dem Pfad zur Konversion war.

  * *[!UICONTROL Multi-Touch Attribution (MTA)]:* verteilt den Gutschein jeder Konversion auf der Grundlage der Häufigkeit des Auftretens des Dimensionswerts (z. B. eines Geräts oder einer Platzierung) auf dem Pfad zur Konversion. Wenn beispielsweise vor der Konversion insgesamt 10 Impressions vorhanden waren, davon 8 auf CTV und 2 auf Mobile, werden 80 % der Credits (0,8) auf CTV-Bildschirme und 0,2 auf Mobile übertragen.

* **\[Regeltyp\]:** (Alle [!UICONTROL Custom]-, [!UICONTROL Conversion]-, [!UICONTROL Device]-, [!UICONTROL Geo]-, [!UICONTROL Segment]- und [!UICONTROL Site]-Berichte mit [!UICONTROL Conversion Metrics]- oder [!UICONTROL Custom Goals]-Spalten; Werbetreibende nur mit Adobe Advertising-Konversionsverfolgung) Wie man innerhalb des Berichts Konversionsdaten in einer Ereignisreihe zuordnet, die zu einer Konversion führt. Sie können mehr als eine Regel auswählen, wenn Sie die Unterschiede zwischen den Regeln vergleichen möchten.

  >[!NOTE]
  >
  >Konversionspfade umfassen alle Impressionen und Klicks innerhalb der Impressions- oder Klick-Lookback-Fenster des Advertisers, die in [!DNL Advertising Search, Social, & Commerce] konfiguriert sind. Klicks werden bei der Konversionszuordnung Impressionen bevorzugt. Alle Klicks in einem Konversionspfad erhalten eine vollständige Gutschrift basierend auf der Attributionsregel. Impressionen werden nur dann gutgeschrieben, wenn im Konversionspfad keine Klicks verfolgt werden.

  * *[!UICONTROL Last Event]:* Attributiert Konversionen dem letzten Klick oder Impression im Konversionspfad.

  * *[!UICONTROL Weight Last More]:* ordnet Konversionen allen Ereignissen im Konversionspfad zu, gewichtet jedoch am meisten das letzte Ereignis und nacheinander weniger die vorherigen Ereignisse.

  * *[!UICONTROL Even Distribution]:* Attributiert Konversionen gleichmäßig jedem Ereignis im Konversionspfad.

  * *[!UICONTROL Weight First More]:* ordnet Konversionen allen Ereignissen im Konversionspfad zu, gewichtet jedoch am meisten das erste Ereignis und nacheinander weniger die folgenden Ereignisse.

  * *[!UICONTROL First Event]:* Attributiert Konversionen dem ersten Klick oder Impression im Konversionspfad.

  * *[!UICONTROL U-shaped]:* ordnet die Konversion allen Ereignissen im Konvertierungspfad zu, gewichtet jedoch am meisten das erste und letzte Ereignis, wobei nacheinander weniger Gewicht auf die Ereignisse in der Mitte des Konvertierungspfads angewendet wird.

  * *[!UICONTROL Display Only]:* Attributiert Konversionen dem letzten DSP-Klick oder der letzten Impression im Konversionspfad. Dazu gehören Video- und verbundene TV-Anzeigen sowie Klicks auf [!DNL Advertising Search, Social, & Commerce] Anzeigen.

  * *[!UICONTROL Social Only]:* veraltet

Siehe auch &quot;[Berechnen der Attributionsregeln für Adobe Advertising](/help/search-social-commerce/reports/attribution-rules.md)&quot;.

* **Lookback:** ([!UICONTROL Household Conversion] Berichte mit [!UICONTROL Conversion Metrics] oder [!UICONTROL Custom Goals] Spalten und [!UICONTROL Path to Conversion], [!UICONTROL Path Length] oder [!UICONTROL Time to Conversion] Berichte nur mit [!UICONTROL Conversion Metrics] Spalten; Advertiser mit Adobe Advertising-Konversionsverfolgung) Innerhalb des Berichts die maximale Anzahl von Tagen nach einem Impressionsereignis oder einem Klickereignis (für [!UICONTROL Path to Conversion], [!UICONTROL Path Length] oder [!UICONTROL Time to Conversion] Berichte), in denen ihm ein Konversionsereignis zugeordnet werden kann. Der Standardwert ist *[!UICONTROL 30 days]*, der Höchstwert 92 Tage.

  >[!TIP]
  >
  >Wenn Sie [[!DNL Adobe] [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md) verwenden, verwenden Sie dasselbe Lookback-Fenster wie in [!DNL Analytics].

**[!UICONTROL Paths as Columns]:** (Alle [!UICONTROL Custom], [!UICONTROL Conversion], [!UICONTROL Device], [!UICONTROL Geo], [!UICONTROL Segment] und [!UICONTROL Site] Berichte mit [!UICONTROL Conversion Metrics] oder [!UICONTROL Custom Goals] Spalten) Welche Konversionstypen werden gemeldet, wenn frühere Ereignisse auf demselben Gerät aufgetreten sind. Sie können bis zu drei Typen einschließen. Für jeden ausgewählten Typ ist eine separate Spalte für jede Konversionsmetrik enthalten und mit dem angegebenen Suffix ([!UICONTROL (tl)], [!UICONTROL (ct)] oder [!UICONTROL (vt)]) versehen:

* *[!UICONTROL Total (TL) = CT + VT \* VT weight]:* Umfasst Konversionen, die Klicks (CT für Clickthrough) und Impressionen (VT für View-Through) zugeordnet wurden. Konversionen, die Impressionen zugeordnet sind, werden mit der angegebenen Durchsichtsgewichtung multipliziert. Die standardmäßige Durchsichtsgewichtung beträgt 100 %, was bedeutet, dass Konversionen, die Impressionen zugeordnet sind, als 100 % des Werts von Konversionen gezählt werden, die Klicks zugeordnet sind.

* *[!UICONTROL With Clicks (CT)]:* Enthält nur Konversionen, die Klicks zugeordnet wurden.

* *[!UICONTROL Impressions Only (VT)]:* Enthält nur Konversionen, die Impressionen zugeordnet wurden, da im Konversionspfad keine Klicks verfolgt wurden.

**[!UICONTROL Conversion Reporting Based On]:** Wie man Konversionsdaten meldet:

* *[!UICONTROL Conversion Timestamp]:* (Standard) Konversionen sind mit dem Konversionsdatum verknüpft.

* *[!UICONTROL Event Timestamp]:* Konversionen werden basierend auf dem Datum der Impression oder des Klicks, die bzw. der die Konversion verursacht hat, gemeldet, wie durch die angegebene [!UICONTROL Attribution Rule Settings] bestimmt.

## [!UICONTROL Add Report Destinations] Abschnitt

**[!UICONTROL Destination Type]:** Wo die abgeschlossenen Berichtsdaten bereitgestellt werden sollen. E-Mail-Ziele können auch Fehlerbenachrichtigungen erhalten. Sie können den Zieltyp nicht mehr ändern, nachdem Sie den Bericht gespeichert haben.

>[!NOTE]
>
>Sie können fertige Berichte jederzeit aus der Ansicht [!UICONTROL Reports] > [!UICONTROL Custom Reports] herunterladen.

* *[!UICONTROL None]:* Es werden keine Berichte oder Benachrichtigungen gesendet.

* *[!UICONTROL Email]:* Um E-Mail-Adressen anzugeben, an die abgeschlossene Berichte oder Benachrichtigungen gesendet werden sollen, wenn der Bericht aufgrund von Fehlern abgebrochen wird.

* *[!UICONTROL FTP]:* Um den fertigen Bericht an einen oder mehrere FTP-Speicherorte zu senden, die Sie im Feld **[!UICONTROL Destination Name]** auswählen müssen.

* *[!UICONTROL FTP SSL] (derzeit in Beta):* Um den abgeschlossenen Bericht an einen oder mehrere FTP-SSL-Speicherorte zu senden, die Sie im Feld **[!UICONTROL Destination Name]** auswählen müssen.

* *[!UICONTROL Google Sheets]:* Um Berichtsdaten an eine bestimmte Tabelle und ein bestimmtes Arbeitsblatt in [!DNL Google Sheets] zu senden. Diese Option wird für [!UICONTROL Household Conversions] Berichte nicht unterstützt. Siehe [[!UICONTROL Google Sheets] Versandeinstellungen](#google-sheets-delivery) unten.

* *[!UICONTROL S3]:* Um den abgeschlossenen Bericht an einen oder mehrere [!DNL Amazon Simple Storage Service] ([!DNL Amazon S3]) Orte zu senden, die Sie im Feld **[!UICONTROL Destination Name]** auswählen müssen.

* *[!UICONTROL sFTP]:* Um den fertigen Bericht an einen oder mehrere SFTP-Speicherorte zu senden, die Sie im Feld **[!UICONTROL Destination Name]** auswählen müssen.

**[!UICONTROL Email]:** (Nur E-Mail-Zieltyp) Geben Sie für jede Adresse die Adresse ein und klicken Sie auf **+**.

**[!UICONTROL Destination Name]:** (nur S3-, FTP-, sFTP- und FTP-SSL-Zieltypen) Die Namen der Berichtsziele, an die der benutzerdefinierte Bericht gesendet wird.

* Um ein vorhandenes Ziel anzugeben, wählen Sie einen Zielnamen aus der Liste aus. Sie können mehrere Zielnamen separat auswählen.

* So erstellen Sie ein neues Ziel:

  1. Klicken Sie auf **Neues Ziel hinzufügen**.

  1. Geben Sie die [Berichtszieleinstellungen](/help/dsp/reports/report-destinations/report-destination-settings.md) ein und klicken Sie auf **Speichern**.

  1. Zurück in den Berichtseinstellungen, klicken Sie auf **Zielnamen aktualisieren.**

     Das neue Ziel ist jetzt in der Liste der vorhandenen Ziele verfügbar und Sie können es optional zum Bericht hinzufügen.

**[!UICONTROL GCP Key]:** ([!UICONTROL Google Sheets] nur Zieltyp) Der Name eines gespeicherten [!DNL Google Sheets] Berichtsziels, das die JSON-Anmeldeinformationen für das Service-Konto enthält. Das Ziel muss zum selben DSP-Konto wie der Bericht gehören.

* Um ein vorhandenes Ziel zu verwenden, wählen Sie seinen Namen unter **[!UICONTROL GCP Key]** aus.
* Wenn ein gespeichertes Ziel nicht aufgeführt wird, klicken Sie auf **[!UICONTROL Refresh GCP Keys]**.
* Um ein Ziel zu erstellen, klicken Sie auf **[!UICONTROL Add New GCP Key]**, um das Zielformular in einer neuen Browser-Registerkarte zu öffnen. Befolgen Sie das Verfahren in &quot;[Erstellen eines Berichtsziels](/help/dsp/reports/report-destinations/report-destination-create.md)&quot;. Wenn Sie fertig sind, kehren Sie zum Bericht zurück und klicken Sie auf **[!UICONTROL Refresh GCP Keys]**, um das Ziel verfügbar zu machen.

**[!UICONTROL Spreadsheet ID]:** ([!UICONTROL Google Sheets] nur Zieltyp) Die ID der Ziel-Tabelle, die den Wert zwischen `/d/` und `/edit` in ihrer [!DNL Google Sheets]-URL darstellt. Geben Sie nur die ID ein, nicht die vollständige URL oder den `gid`-Wert des Arbeitsblatts. Die ID kann 1-128 Buchstaben, Ziffern, Bindestriche oder Unterstriche enthalten.

**[!UICONTROL Sheet Name]:** ([!UICONTROL Google Sheets] nur Zieltyp) Der genaue Name der vorhandenen Arbeitsblatt-Registerkarte, die aktualisiert werden soll. Der Name ist erforderlich und kann bis zu 100 Zeichen enthalten.

>[!MORELIKETHIS]
>
>* [Über benutzerdefinierte Berichte](/help/dsp/reports/report-about.md)
>* [Benutzerdefinierten Bericht erstellen](/help/dsp/reports/report-create.md)
>* [Benutzerdefinierten Bericht duplizieren](/help/dsp/reports/report-copy.md)
>* [Benutzerdefinierten Bericht bearbeiten](/help/dsp/reports/report-edit.md)
>* [Benutzerdefinierten Bericht herunterladen](/help/dsp/reports/report-download.md)
>* [Benutzerdefinierten Bericht ausführen](/help/dsp/reports/report-run-now.md)
>* [Benutzerdefinierte Berichtseinstellungen](/help/dsp/reports/report-settings.md)
>* [Über Berichtsziele](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Verfügbare Berichtsspalten](/help/dsp/reports/report-columns.md)
