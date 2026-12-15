---
title: (Neue Benutzeroberfläche) Verwalten benutzerdefinierter Warnhinweise
description: Erfahren Sie, wie Sie benutzerdefinierte Warnhinweise und Warnhinweisvorlagen erstellen, konfigurieren, anhalten, aktivieren, löschen, anzeigen und exportieren.
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 6254e9c53aecc39b28ce288927d3647655f84f1a
workflow-type: tm+mt
source-wordcount: '1867'
ht-degree: 0%
---
# (Neue Benutzeroberfläche) Verwalten benutzerdefinierter Warnhinweise

Erstellen Sie Warnhinweisvorlagen, um zu identifizieren, wann ein Portfolio, ein Konto, eine Kampagne, eine Anzeigengruppe, eine Anzeige, ein Keyword oder eine Produktgruppe während eines bestimmten Zeitraums bestimmte Bedingungen erfüllt - z. B. eine Leistungsmetrik -, und generieren Sie dann einen Warnhinweis. Warnhinweise sind für einen einzelnen Werbetreibenden verfügbar. Warnhinweise enthalten alle Spalten in der entsprechenden Standardansicht. Warnhinweise auf Kampagnenebene enthalten beispielsweise alle Spalten in der Standardansicht [!UICONTROL Campaigns].

Sie können Warnhinweisvorlagen entweder auf der Registerkarte [!UICONTROL Alert Templates] im Bedienfeld [!UICONTROL Custom Alerts] oder oben auf einer beliebigen Seite erstellen.

Wenn eine Warnhinweisinstanz für eine Warnhinweisvorlage ausgelöst wird:

* Die angegebenen Empfänger erhalten eine E-Mail-Benachrichtigung. Wenn der Warnhinweis bis zu 1.000 Datensätze enthält, enthält der E-Mail-Hinweis eine [CSV](/help/search-social-commerce/glossary.md#c-d)-Datei mit den Warnhinweisdaten, einschließlich der Daten für alle Entitäten, die den Warnhinweis ausgelöst haben.

* Der Warnhinweis wird auf der Registerkarte [!UICONTROL Triggered Alerts] im Bedienfeld [!UICONTROL Custom Alert Templates] aufgeführt.<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## Anwendungsbeispiele

Verwenden Sie die folgenden Beispiele, um Leistungsprobleme und Lücken bei der Kontokonfiguration zu identifizieren. Ersetzen Sie die Beispielschwellenwerte durch für Ihr Unternehmen geeignete Werte und wählen Sie die Konversionsmetrik aus, die für Ihr Ziel steht.

Die unter [!UICONTROL Alert me when] verfügbaren Spalten hängen vom Advertiser und der unter [!UICONTROL What entity to monitor?] ausgewählten Entität ab. Verwenden Sie nur Spalten und Operatoren, die für diese Entität verfügbar sind. Für berechnete Kennzahlen wie CPA, ROI oder ein Tracking-Verhältnis wählen Sie eine vorhandene Metrik aus oder erstellen Sie zuerst [eine benutzerdefinierte Metrik](/help/search-social-commerce/common-tasks/custom-metrics/custom-metric-create.md) und bestätigen Sie, dass sie in der Bedingungsliste angezeigt wird. In einer Warnbedingung können Sie keine Formel direkt eingeben.

Alle Bedingungen in einem Warnhinweis werden mit AND verbunden. Um einen Warnhinweis Trigger, wenn eine von mehreren Bedingungen erfüllt ist, erstellen Sie für jede Bedingung eine separate Warnhinweisvorlage.

In den folgenden Ausdrücken steht *X* für Ihren Schwellenwert und *Konversionen* für Ihre ausgewählte Konversionsmetrik. Die Ausdrücke fassen die Bedingungen zusammen, die in der Benutzeroberfläche ausgewählt werden sollen. Es handelt sich nicht um Formeln, die eingegeben werden müssen.

| Anwendungsfall | Zu überwachende Entität | Beispielbedingungen und Datenfenster | Zweck |
|---|---|---|---|
| Hoher CPA oder niedriger ROI | [!UICONTROL Campaign] oder [!UICONTROL Ad Group] | CPA `>` *X*<br> Separater Warnhinweis: ROI `<` *X*<br> Fenster: [!UICONTROL Last 7 Days] oder ein anderer Bereich mit ausreichend Konversionen. Ordnen Sie jeden Schwellenwert der Definition und den Einheiten der ausgewählten Metrik zu. | Identifizieren Sie Kampagnen oder Anzeigengruppen, die die Effizienzziele nicht erreichen. Verwenden Sie für Ausgaben ohne Konversionen das Beispiel „Hohe Kosten ohne Konversionen“ anstelle eines CPA-Verhältnisses mit einem Nenner von null. |
| Hohe Kosten ohne Konversionen | [!UICONTROL Campaign] oder [!UICONTROL Ad Group] | [!UICONTROL Cost] `>` *x* UND *Konversionen* `= 0`<br>Fenster: [!UICONTROL Last 7 Days]. | Identifizieren Sie Ausgaben, die nicht die gewünschten Konversionen erzeugen. |
| Hoher CPC für den Markendatenverkehr | [!UICONTROL Campaign], [!UICONTROL Ad Group] oder [!UICONTROL Keyword] | [!UICONTROL CPC] `>` *x* UND Name `contains "brand"`<br>Fenster: [!UICONTROL Last 7 Days]. Ersetzen Sie die Namensbedingung durch Ihre Markenbenennungskonvention oder eine verfügbare Klassifizierungsbedingung für die Bezeichnung. | Identifizieren Sie steigende Klickkosten für Ihre Marke. Verwenden Sie eine Namenskonvention oder -bezeichnung, die den Marken-Traffic zuverlässig unterscheidet. |
| Keyword-Klicks ohne Konversionen | [!UICONTROL Keyword] | [!UICONTROL Clicks] `>` *x* UND *Konversionen* `= 0`<br>Fenster: [!UICONTROL Last 7 Days]. | Identifizieren Sie Schlüsselwörter, die Klicks auslösen, ohne die gewünschten Konversionen zu erzeugen. |
| Keyword-Impressionen ohne Klicks | [!UICONTROL Keyword] | [!UICONTROL Impressions] `>` *x* UND [!UICONTROL Clicks] `= 0`<br>Fenster: [!UICONTROL Last 7 Days]. | Identifizieren Sie Schlüsselwörter, die offen gelegt werden, aber keine Clickthrough-Aktivität aufweisen. |
| Anzeigen-Impressionen ohne Kosten | [!UICONTROL Ad] | [!UICONTROL Impressions] `>` *x* UND [!UICONTROL Cost] `= 0`<br>Fenster: [!UICONTROL Last 7 Days]. | Identifizieren Sie Anzeigen mit Impressionen, aber ohne aufgezeichnete Kosten. Überprüfen Sie die Klicks und Clickthrough-Rate, um die Interaktion zu bewerten. |
| Aktive Kampagnen ohne Ausgaben | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` UND [!UICONTROL Cost] `= 0`<br>Fenster: [!UICONTROL Yesterday]. | Identifizieren Sie unerwartete Inaktivität. Untersuchen Sie nach Bedarf Versand, Genehmigungen, Budgets, Abrechnung und Datensynchronisierung. |
| Aktive Kampagnen ohne Konversionen | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` UND *Konversionen* `= 0`<br>Fenster: [!UICONTROL Yesterday], oder [!UICONTROL Last 7 Days] für Kampagnen mit niedrigerem Konversionsvolumen. | Mögliche Probleme beim Versand, bei der Website oder beim Tracking identifizieren. Prüfen Sie den Traffic und das normale Konversionsvolumen, bevor Sie Schlussfolgerungen ziehen. |
| Geringe Klickrate von Adobe Analytics-Instanzen | [!UICONTROL Campaign] | Verhältnis von Instanzen zu Klicks `< 0.5` UND [!UICONTROL Clicks] `> 0`<br>Fenster: [!UICONTROL Yesterday]. Erstellen Sie zunächst eine benutzerdefinierte numerische Metrik für `instances / clicks` mithilfe der verfügbaren Metrik [!DNL Analytics] Instanzen. | Kennzeichnet einen Quotienten von unter 50 % für die Untersuchung. Verwenden Sie den tatsächlichen importierten Metriknamen und bestätigen Sie, dass die benutzerdefinierte Metrik als Warnbedingung verfügbar ist. |
| Keine Adobe Analytics-Seitenansichten | [!UICONTROL Campaign] | Seitenansichten `= 0`<br>Fenster: [!UICONTROL Yesterday]. Erfordert eine importierte [!DNL Analytics]-Seitenansichtsmetrik, die als Warnbedingung verfügbar ist. | Identifizieren Sie Kampagnen ohne aufgezeichnete Seitenansichten. Überprüfen Sie die Traffic- und Datenverfügbarkeit, um Inaktivität von einer möglichen Site oder einem Tracking-Problem zu unterscheiden. |
| Aktive Kampagnen ohne Portfolio | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` UND [!UICONTROL Portfolio] `=` [!UICONTROL unassigned]. | Identifizieren Sie Kampagnen, die einem Portfolio zugewiesen werden müssen. Überprüfen, ob das Fehlen einer Zuweisung vorsätzlich ist. |
| Aktive Kampagnen ohne Kennzeichnung | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` UND Klassifizierung `=` [!UICONTROL unassigned]. Erfordert, dass diese Klassifizierungsspalte und dieser Operator verfügbar sind. | Identifizieren Sie fehlende Kennzeichnungen, die in Berichten zu einer unvollständigen Segmentierung führen können. Erstellen Sie für jede Klassifizierung, die Sie unabhängig überprüfen müssen, eine separate Vorlage. |

Berücksichtigen Sie bei Beispielen, die Konversionen oder [!DNL Analytics] Metriken verwenden, bei der Auswahl des Datenfensters und der Benachrichtigungszeit die normalen Reporting- und Attributionsverzögerungen. Ein Warnhinweis identifiziert übereinstimmende Bedingungen. Er ermittelt nicht die Ursache eines Problems.

## Die Ansicht [!UICONTROL Custom Alerts]

Um den Bereich [!UICONTROL Custom Alerts] zu öffnen, klicken Sie oben rechts auf ![Benutzerdefinierter Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerdefinierter Warnhinweis").

Das Bedienfeld [!UICONTROL Custom Alerts] enthält die Ansicht [!UICONTROL Alert Templates], in der alle für das Konto erstellten Warnhinweisvorlagen aufgelistet sind, aus denen Sie Warnhinweisvorlagen erstellen, bearbeiten, anhalten, reaktivieren und löschen können. Die Ansicht [!UICONTROL Triggered Alerts] listet die generierten Warnhinweisinstanzen auf.

## Verfügbare Aktionen

* [Ausgelöste Warnhinweise anzeigen](#alert-view)

* [Benutzerdefinierte Warnhinweisvorlagen anzeigen](#alert-template-view)

* [Erstellen einer benutzerdefinierten Warnhinweisvorlage](#alert-template-create)

* [Bearbeiten einer benutzerdefinierten Warnhinweisvorlage](#alert-template-edit)

* [Anhalten einer benutzerdefinierten Warnmeldungsvorlage](#alert-template-pause)

* [Aktivieren einer benutzerdefinierten Warnhinweisvorlage](#alert-template-activate)

* [Löschen einer benutzerdefinierten Warnhinweisvorlage](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## Ausgelöste Warnhinweise anzeigen {#alert-view}

1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benutzerdefinierter Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerdefinierter Warnhinweis").

1. Klicken Sie auf die Registerkarte **[!UICONTROL Triggered Alerts]**.

1. (Optional) Filtern Sie die Liste, um Warnhinweise für einen bestimmten Entitätstyp einzuschließen, oder suchen Sie im Vorlagennamen nach einer Textzeichenfolge. Bei Suchabfragen wird nicht zwischen Groß- und Kleinschreibung unterschieden.

## Benutzerdefinierte Warnhinweisvorlagen anzeigen {#alert-template-view}

1. Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benutzerdefinierter Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerdefinierter Warnhinweis"), der auf der Registerkarte [!UICONTROL Alert Templates] geöffnet wird.

1. (Optional) Filtern Sie die Liste, um Warnhinweise für einen bestimmten Entitätstyp einzuschließen, oder suchen Sie im Vorlagennamen nach einer Textzeichenfolge. Bei Suchabfragen wird nicht zwischen Groß- und Kleinschreibung unterschieden.

1. (Optional) Um alle Kriterien für eine Warnhinweisvorlage anzuzeigen, klicken Sie auf die Anzahl der Kriterien (z. B. ![Schaltfläche für benutzerdefinierte Warnhinweiskriterien als Beispiel](/help/search-social-commerce/assets/custom-alert-criteria.png "Schaltfläche für benutzerdefinierte Warnhinweiskriterien als Beispiel").

## Erstellen einer benutzerdefinierten Warnhinweisvorlage {#alert-template-create}

Neue Warnhinweisvorlagen haben den Status &quot;[!UICONTROL Active]&quot;.

1. Führen Sie einen der folgenden Schritte aus:

   * Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benutzerspezifischer Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerspezifischer Warnhinweis") > **[!UICONTROL Create Custom Alert]**.

   * Klicken Sie oben rechts auf einer beliebigen Seite auf ![Benutzerdefinierter Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerdefinierter Warnhinweis") > **[!UICONTROL View Custom Alerts]**, der auf der Registerkarte [!UICONTROL Alert Templates] geöffnet wird. Klicken Sie auf **[!UICONTROL Create Alert]**.

1. Geben Sie im Formular [!UICONTROL Create Custom Alert] die [Warnhinweiseinstellungen](#alert-template-settings) an: **[!UICONTROL Alert name]**, **[!UICONTROL What entity to monitor?]**, **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** und **[!UICONTROL Notify me]**.

1. Klicken Sie auf **[!UICONTROL Create Alert]**.

## Bearbeiten einer benutzerdefinierten Warnhinweisvorlage {#alert-template-edit}

1. Klicken Sie oben rechts auf ![Benutzerdefinierter Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerdefinierter Warnhinweis") > **[!UICONTROL View Custom Alerts]**, der auf der Registerkarte [!UICONTROL Alert Templates] geöffnet wird.

1. (Optional) Filtern Sie die Liste, um Warnhinweise für einen bestimmten Entitätstyp einzuschließen, oder suchen Sie im Vorlagennamen nach einer Textzeichenfolge. Bei Suchabfragen wird nicht zwischen Groß- und Kleinschreibung unterschieden.

1. Klicken Sie neben dem Vorlagennamen auf ![Bearbeiten](/help/search-social-commerce/assets/edit-new.png "Bearbeiten").

1. Bearbeiten Sie im Formular [!UICONTROL Edit Custom Alert] die [Warnhinweiseinstellungen](#alert-template-settings), einschließlich der **[!UICONTROL Alert name]** und der Einstellungen unter **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** und **[!UICONTROL Notify me]**.

   Sie können den überwachten Entitätstyp nicht ändern, wenn Sie eine Warnhinweisvorlage bearbeiten.

1. Klicken Sie auf **[!UICONTROL Update Alert]**.

## Anhalten einer benutzerdefinierten Warnmeldungsvorlage {#alert-template-pause}

1. Klicken Sie oben rechts auf ![Benutzerdefinierter Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerdefinierter Warnhinweis") > **[!UICONTROL View Custom Alerts]**, der auf der Registerkarte [!UICONTROL Alert Templates] geöffnet wird.

1. (Optional) Filtern Sie die Liste, um Warnhinweise für einen bestimmten Entitätstyp einzuschließen, oder suchen Sie im Vorlagennamen nach einer Textzeichenfolge. Bei Suchabfragen wird nicht zwischen Groß- und Kleinschreibung unterschieden.

1. Wählen Sie in der Vorlagenzeile *[!UICONTROL Paused]* aus.

## Aktivieren einer benutzerdefinierten Warnhinweisvorlage {#alert-template-activate}

1. Klicken Sie oben rechts auf ![Benutzerdefinierter Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerdefinierter Warnhinweis") > **[!UICONTROL View Custom Alerts]**, der auf der Registerkarte [!UICONTROL Alert Templates] geöffnet wird.

1. (Optional) Filtern Sie die Liste, um Warnhinweise für einen bestimmten Entitätstyp einzuschließen, oder suchen Sie im Vorlagennamen nach einer Textzeichenfolge. Bei Suchabfragen wird nicht zwischen Groß- und Kleinschreibung unterschieden.

1. Wählen Sie in der Vorlagenzeile *[!UICONTROL Active]* aus.

## Löschen einer benutzerdefinierten Warnhinweisvorlage {#alert-template-delete}

Sie können nur die von Ihnen erstellten Warnhinweisvorlagen löschen.

1. Klicken Sie oben rechts auf ![Benutzerdefinierter Warnhinweis](/help/search-social-commerce/assets/custom-alert.png "Benutzerdefinierter Warnhinweis") > **[!UICONTROL View Custom Alerts]**, der auf der Registerkarte [!UICONTROL Alert Templates] geöffnet wird.

1. (Optional) Filtern Sie die Liste, um Warnhinweise für einen bestimmten Entitätstyp einzuschließen, oder suchen Sie im Vorlagennamen nach einer Textzeichenfolge. Bei Suchabfragen wird nicht zwischen Groß- und Kleinschreibung unterschieden.

1. Klicken Sie in der Vorlagenzeile auf ![Löschen](/help/search-social-commerce/assets/delete-new.png "Löschen").

1. Klicken Sie im Bestätigungsnachrichtenfeld auf **[!UICONTROL Delete]**.

## Einstellungen für benutzerdefinierte Warnhinweisvorlagen {#alert-template-settings}

| Abschnitt | Parameter | Beschreibung |
|--- |--- |--- |
| | [!UICONTROL Alert name] | Ein eindeutiger Name für den Warnhinweis. Sie muss mindestens fünf Zeichen enthalten. |
| | [!UICONTROL What entity to monitor?] | (Nur neue Warnhinweisvorlagen) Der zu bewertende Entitätstyp: <i>[!UICONTROL Portfolio]</i>, <i>[!UICONTROL Campaign]</i>, <i>[!UICONTROL Ad Group]</i>, <i>[!UICONTROL Keyword]</i>, <i>[!UICONTROL Ad]</i>, <i>[!UICONTROL Account]</i> oder <i>[!UICONTROL Product Group]</i>. |
| [!UICONTROL Alert me when] | \[Definierte Bedingungen\] | Die Bedingungen für das Auslösen des Warnhinweises zu dem unter [!UICONTROL Notify me] angegebenen Zeitpunkt. Die verfügbaren Spalten variieren je nach Entitätstyp. Alle Bedingungen werden mit der booleschen Funktion UND verbunden, was bedeutet, dass alle angegebenen Bedingungen erfüllt sein müssen.<ul><li><p>Gehen Sie wie folgt vor, um eine Bedingung zu definieren:</p><ol><li><p>Wählen Sie im Menü [!UICONTROL Select Condition] einen Spaltennamen aus. Geben Sie optional eine Textzeichenfolge ein, um die Spaltennamen zu filtern.</p></li><li><p>Definieren Sie die Bedingung für die Spalte :</p><ul><li><p>(Bedingungen ohne Eingabefelder) Klicken Sie neben dem zweiten Menü auf den ![Abwärtspfeil](/help/search-social-commerce/assets/arrow-down-expand.png "Abwärtspfeil") und aktivieren Sie dann die Kontrollkästchen neben den einzelnen einzuschließenden Werten.</p></li><li><p>(Alle anderen Bedingungen mit Eingabefeldern) Select Sie einen -Operator aus dem zweiten Menü aus, und geben Sie dann den entsprechenden Wert ein.</p><p>Wenn Sie beispielsweise die Spalte [!UICONTROL Clicks] ausgewählt haben und nur Zeilen mit mehr als 100 Klicks zurückgeben möchten, wählen Sie [!UICONTROL greater than] aus und geben Sie im Eingabefeld 100 ein.</p><p>Je nach Datentyp können die verfügbaren Operatoren <i>[!UICONTROL greater than]</i>, <i>[!UICONTROL less than]</i>, <i>[!UICONTROL equals]</i>, <i>[!UICONTROL contains]</i>, <i>[!UICONTROL doesn't contain]</i>, <i>[!UICONTROL starts with]</i>, <i>[!UICONTROL ends with]</i>, <i>[!UICONTROL no value]</i>, <i>[!UICONTROL has value]</i>, <i>[!UICONTROL before]</i>, <i>[!UICONTROL after]</i> oder <i>[!UICONTROL no date]</i> sein.</p><p>Für unterstützte numerische Metriken können Sie auch [!UICONTROL increases by] oder [!UICONTROL decreases by] auswählen, um die Leistung über Datumsbereiche hinweg zu vergleichen. Diese Operatoren sind nicht für Eigenschaften wie [!UICONTROL Budget] verfügbar. Geben Sie einen positiven Betrag ein, um eine Erhöhung oder Verringerung von mindestens diesem Betrag zu identifizieren, und wählen Sie die unten beschriebene [!UICONTROL Date comparison format].</p><p>**Hinweis:** Bei Textwerten wird nicht zwischen Groß- und Kleinschreibung unterschieden. Wenn Sie beispielsweise nach Kampagnen filtern, bei denen im Namen „Darlehen“ enthalten ist, können die Ergebnisse „Verbraucherkredite“ und „Kreditanträge“ enthalten.</p></li></ul></li></ol></li><li><p>Um eine weitere Bedingung hinzuzufügen, klicken Sie auf [!UICONTROL Add Condition] und definieren Sie die Bedingung in der neuen Zeile.</p></li><li><p>Um eine Bedingung zu entfernen, klicken Sie neben der Bedingung auf ![Löschen](/help/search-social-commerce/assets/delete.png "Löschen").</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | (Wenn mindestens eine Bedingung [!UICONTROL increases by] oder [!UICONTROL decreases by] verwendet) So drücken Sie die Änderung zwischen dem ausgewählten Zeitraum und dem Vergleichszeitraum aus:<ul><li><i>[!UICONTROL Variance(#)]</i> (Standard): drückt die Änderung als numerischen Wert aus. Vergleichsbedingungswerte zeigen ein Suffix # an.</li><li><i>[!UICONTROL Percentage(%)]</i>: Geben Sie die Änderung als Prozentsatz an. Vergleichsbedingungswerte zeigen ein Suffix von % an.</li></ul>Das ausgewählte Format gilt für alle Metriken, die im Warnhinweis einen Datumsvergleich verwenden. Andere Bedingungen werden dadurch nicht beeinflusst. Durch das Ändern des Formats werden die eingegebenen Werte nicht konvertiert. Überprüfen und passen Sie die Vergleichsbedingungswerte nach Bedarf an. |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | Der rollierende Datumsbereich, für den die Bedingungen für den Warnhinweis ausgewertet werden sollen. Metriken werden aggregiert über den gesamten Datumsbereich ausgewertet. Select-Vorgabe, von *[!UICONTROL Yesterday]* bis *[!UICONTROL Last 180 Days]*, oder *[!UICONTROL Custom]* auswählen, um einen [!UICONTROL Window length]- und [!UICONTROL Starting from]-Versatz anzugeben. Benutzerdefinierte Fenster sind relative Intervalle, keine festen Kalenderdaten und bewegen sich bei der Ausführung des Warnhinweises vorwärts.<br><br>Für Bedingungen, die [!UICONTROL increases by] oder [!UICONTROL decreases by] verwenden, wählt Search, Social und Commerce automatisch den unmittelbar vorangehenden, gleich langen Vergleichszeitraum aus. Beispielsweise wird [!UICONTROL Last 7 Days] mit [!UICONTROL Previous 7 Days] verglichen. Ein benutzerdefiniertes Fenster von sieben Tagen wird mit den sieben Tagen unmittelbar vor diesem Fenster verglichen. |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | (Wenn [!UICONTROL Custom] ausgewählt ist) Die Anzahl der Tage im rollierenden Intervall. Geben Sie eine ganze Zahl von mindestens 1 ein. Der Anfangswert ist 7 Tage. |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | (Wenn [!UICONTROL Custom] ausgewählt ist) Der Versatz in Tagen, der zur Positionierung des rollierenden Intervalls verwendet wird. Geben Sie eine ganze Zahl von mindestens 1 ein. Der Anfangswert ist 1 Tag. Überprüfen Sie das berechnete Intervall, das unter den Feldern des benutzerdefinierten Fensters angezeigt wird. Gespeicherte Werte werden beim Bearbeiten der Warnhinweisvorlage wiederhergestellt. |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | Wie oft der Warnhinweis auf die angegebenen Bedingungen prüft und, wenn alle Bedingungen erfüllt sind, E-Mail-Benachrichtigungen sendet. Select [!UICONTROL Daily], [!UICONTROL Weekly] oder [!UICONTROL Every month], und wählen Sie dann den entsprechenden Tag und die entsprechende Uhrzeit aus. **Hinweis:** Dieser Wert hat keine Auswirkungen auf den Auswertungszeitraum. |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | (Nur vom Ersteller der Warnhinweisvorlage bearbeitbar; für alle anderen schreibgeschützt) Benutzer von Registered Search, Social und Commerce, an die Benachrichtigungen gesendet werden sollen, wenn ein Warnhinweis ausgelöst wird. Standardmäßig ist der Name Ihres Benutzerkontos ausgewählt. Optional können Sie Benutzer mit Zugriff auf die Daten des Werbetreibenden hinzufügen oder entfernen.<br><br>Wenn der Warnhinweis bis zu 1.000 Datensätze enthält, wird eine CSV-Version des Warnhinweises an die E-Mail-Nachricht angehängt. |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
