---
title: Generieren und Implementieren eines Adobe Advertising-Konversionsverfolgungs-Tags
description: Erfahren Sie, wie Sie ein Adobe Advertising-Konversions-Tag erstellen, um Ihre Konversionsereignisse zu verfolgen.
exl-id: 02492162-96a0-4a91-8896-dd0f72199f79
feature: Search Tools, Search Tracking
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 9f383e89-9ec3-5629-8dc3-d5aa5ab0be32
    internal-label: Search Tools
  - id: 2206c6aa-b5c2-51b3-88e0-706d57048fe4
    internal-label: Search Tracking
source-git-commit: ae9c98046013fddda4d90b2e1fc7f678049e56d6
workflow-type: tm+mt
source-wordcount: '1628'
ht-degree: 0%
---
# Generieren und Implementieren eines Adobe Advertising-Konversionsverfolgungs-Tags

*Nur Werbetreibende mit Adobe Advertising-Konversionsverfolgung*

Erstellen Sie für jeden Satz von Metriken, den Sie verfolgen möchten, ein separates Konversions-Tag . Sie können Tags in Search, Social und Commerce oder mithilfe von Tags in Adobe Experience Platform (ehemals Adobe Experience Platform Launch) mit der Adobe Advertising-Erweiterung generieren.

## (Neue Benutzeroberfläche) Generieren und Implementieren eines Conversion-Tracking-Tags in Search, Social und Commerce

>[!NOTE]
>
>Mit dieser Funktion werden den Web-Seiten des Werbetreibenden keine Bild-Tags oder [!DNL JavaScript]-Tags hinzugefügt. Stellen Sie dem Werbetreibenden oder der Agentur die Tags mit einer Liste von Web-Seiten zur Verfügung, auf denen jeder Tag eingefügt werden soll. Die Tags müssen gemäß dem üblichen Verfahren des Advertisers zur Aktualisierung von Web-Seiten hinzugefügt werden.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Klicken Sie in der Hauptsymbolleiste auf **[!UICONTROL Conversion Tag]**.

1. Geben Sie die [Konversions-Tag-Einstellungen](#conversion-tag-settings) an.

1. Klicken Sie auf **[!UICONTROL Generate]**.

1. Klicken Sie auf **[!UICONTROL Copy]**, um das Tag in die Zwischenablage zu kopieren. Geben Sie dem Advertiser oder der Agentur das Tag zur Implementierung.

>[!NOTE]
>
>Jede Metrik im neuen Konversions-Tag wird automatisch unter [!UICONTROL Goals] > [!UICONTROL Conversions] aufgelistet, selbst wenn sie nicht implementiert ist oder die Web-Seiten, auf denen sie sich befindet, keine Klicks erhalten haben. Dieses Verhalten unterscheidet sich vom Verhalten von Metriken in Tags, die manuell oder an anderer Stelle erstellt wurden und die erst dann in [!UICONTROL Admin] > [!UICONTROL Conversions] aufgeführt werden, wenn auf einer der Web-Seiten, auf denen sie sich befindet, ein Klick erfolgt ist. In allen Fällen ist jedoch jede Metrik zunächst von den Portfoliozielen, Berichten und Ansichten ausgeschlossen, bis Sie sie explizit verfügbar machen. Bevor Sie die Metriken zu Portfoliozielen hinzufügen, sollten Sie zunächst die Metriken verfügbar machen und sie zu Berichten hinzufügen, um zu überprüfen, wann sie Klicks erhalten.

### Einstellungen für Adobe Advertising-Konversions-Tags {#conversion-tag-settings}

**[!UICONTROL Tag Type]:** Der Typ des zu erstellenden Tags:

* *[!UICONTROL JavaScript]:*, um ein JavaScript-Tag zu erstellen.

* *[!UICONTROL Image]:* Erstellen Sie ein Bild-Tag, um ein für Endbenutzer unsichtbares transparentes Bild (Pixel) mit 1 Pixel x 1 Pixel auf der Web-Seite anzuzeigen. Als Best Practice wird empfohlen, Bild-Tags nur dann zu verwenden, wenn die Site eine Richtlinie gegen die Verwendung von JavaScript-Tags hat.

Weitere Informationen zu den Unterschieden zwischen den Tag-Typen finden Sie unter [Häufig gestellte Fragen zu Adobe Advertising-Konversions- und Seitenansichts-Tracking-Tags](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md).“

**[!UICONTROL Include unique transaction IDs]:** (Optional) Enthält eine Transaktions-ID-Eigenschaft (`ev_transid=<transid>`) im Tag. Die Option ist standardmäßig ausgewählt.

Wenn Sie diese Option auswählen, muss der Advertiser nach Abschluss der Transaktion einen eindeutigen Wert für `<transid>` generieren (z. B. eine tatsächliche Auftrags-ID) und ihn an Adobe Advertising zurückgeben, z. B. `ev_transid=0123`. Adobe Advertising verwendet die Transaktions-ID, um doppelte Transaktionen mit derselben Transaktions-ID und demselben Eigenschaftswert zu eliminieren. Die Transaktions-ID darf keine kaufmännischen Und-Zeichen (`&`) enthalten, die als Parametertrennzeichen reserviert sind. Die Transaktions-ID ist in [dem [!UICONTROL Transaction Report]](/help/search-social-commerce/legacy-ui/reports/management/basic-advanced/transaction-report.md) enthalten, mit dem Sie Daten in Search, Social und Commerce mit den Daten des Advertisers validieren können.

Wenn die Daten keine eindeutige ID pro Transaktion enthalten, generiert Adobe Advertising weiterhin eine auf der Grundlage der Transaktionszeit.

>[!NOTE]
>
>Wenn Sie [Transaktions-ID-Feeds](/help/search-social-commerce/tracking/feed-transaction-id.md) mit Konversionsdaten für Offline-Konversionen senden, müssen Sie die Transaktions-ID (`ev_transid`) für den Online-Teil der Transaktion in den Feed-Daten für Offline-Teile der Transaktion übermitteln.

**[!UICONTROL JS Version]:** ([!DNL JavaScript] Tags only) Welche Version des zu erstellenden [!DNL JavaScript] Tags: *[!UICONTROL v2]* (Standard) oder *[!UICONTROL v3]*.

**[!UICONTROL Security]:** Das Sicherheitsprotokoll für Ihre Website erstellt: *[!UICONTROL Standard]* (für Websites, die HTTP verwenden) oder *[!UICONTROL Secure]* (für Websites, die HTTPs verwenden).

**[!UICONTROL Properties]:** Mindestens eine Konversionsmetrik, die verfolgt werden soll, wenn ein Endbenutzer eine Seite mit dem Konversions-Tag aufruft. Um eine Metrik zur Liste hinzuzufügen, geben Sie den Namen der Metrik in das Feld &quot;[!UICONTROL Property name]&quot; ein und klicken Sie auf **[!UICONTROL Add]**.

Wenn mehrere Metriken verfolgt werden, werden sie durch ein kaufmännisches Und-Zeichen (`&`) im Tag verbunden, z. B. `ev_Property1=<Property1>&ev_Property2=<Property2>`.

>[!NOTE]
>
>Metriken, die dieser Liste hinzugefügt wurden, werden nirgendwo gespeichert oder in die [!UICONTROL Conversions]-Liste des Clients auf der Registerkarte [!UICONTROL Admin] integriert. Metriken werden jedoch automatisch zur Liste [!UICONTROL Conversions] des Kunden hinzugefügt, sobald Adobe Advertising Daten für eine Metrik erfasst. Dies geschieht, wenn das Konversions-Tag auf einer Seite implementiert wird und ein Endbenutzer eine Transaktion abschließt, die diese Seite öffnet.

## (veraltete Benutzeroberfläche) Erstellen und Implementieren eines Konversionsverfolgungstags in Search, Social und Commerce

>[!NOTE]
>
>Mit dieser Funktion werden den Web-Seiten des Werbetreibenden keine Bild-Tags oder [!DNL JavaScript]-Tags hinzugefügt. Stellen Sie dem Werbetreibenden oder der Agentur die Tags mit einer Liste von Web-Seiten zur Verfügung, auf denen jeder Tag eingefügt werden soll. Die Tags müssen gemäß dem üblichen Verfahren des Advertisers zur Aktualisierung von Web-Seiten hinzugefügt werden.

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Search, Social, & Commerce]> [!UICONTROL Tools] >[!UICONTROL Conversion Tags]**.

1. Geben Sie die [Konversions-Tag-Einstellungen](#conversion-tag-settings-legacy) an.

1. Tag generieren:

   * Wenn die Website HTTP verwendet, klicken Sie auf **[!UICONTROL Generate Conversion Tag]**.

   * Wenn die Website auf einem sicheren Server (HTTPS) ausgeführt wird, klicken Sie auf **[!UICONTROL Generate Secure Conversion Tag]**.

1. Kopieren Sie das Tag aus dem Dialogfeld und fügen Sie es nach Bedarf auf den entsprechenden Web-Seiten ein.

>[!NOTE]
>
>Jede Metrik im neuen Konversions-Tag wird automatisch unter [!UICONTROL Admin] > [!UICONTROL Conversions] aufgeführt, selbst wenn sie nicht implementiert ist oder die Web-Seiten, auf denen sie sich befindet, keine Klicks erhalten haben. Dieses Verhalten unterscheidet sich vom Verhalten von Metriken in Tags, die manuell oder an anderer Stelle erstellt wurden und die erst dann in [!UICONTROL Admin] > [!UICONTROL Conversions] aufgeführt werden, wenn auf einer der Web-Seiten, auf denen sie sich befindet, ein Klick erfolgt ist. In allen Fällen ist jedoch jede Metrik zunächst von den Portfoliozielen, Berichten und Ansichten ausgeschlossen, bis Sie sie explizit verfügbar machen. Bevor Sie die Metriken zu Portfoliozielen hinzufügen, sollten Sie jedoch zunächst die Metriken verfügbar machen und sie zu Berichten hinzufügen, um zu überprüfen, wann sie Klicks erhalten.

### Einstellungen für Adobe Advertising-Konversions-Tags {#conversion-tag-settings-legacy}

**[!UICONTROL Tag Type]:** Der Typ des zu erstellenden Tags:

* *[!UICONTROL Image]:* Erstellen Sie ein Bild-Tag, um ein für Endbenutzer unsichtbares transparentes Bild (Pixel) mit 1 Pixel x 1 Pixel auf der Web-Seite anzuzeigen. Als Best Practice wird empfohlen, Bild-Tags nur dann zu verwenden, wenn die Site eine Richtlinie gegen die Verwendung von JavaScript-Tags hat.

* *[!UICONTROL JavaScript]:*, um ein JavaScript-Tag zu erstellen.

Weitere Informationen zu den Unterschieden zwischen den Tag-Typen finden Sie unter [Häufig gestellte Fragen zu Adobe Advertising-Konversions- und Seitenansichts-Tracking-Tags](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md).“

**[!UICONTROL Tag Properties]:** Mindestens eine Konversionsmetrik, die verfolgt werden soll, wenn ein Endbenutzer eine Seite mit dem Konversions-Tag aufruft. Um eine Metrik zur Liste hinzuzufügen, geben Sie den Namen der Metrik in das Feld &quot;[!UICONTROL Add new property]&quot; ein und klicken Sie auf **[!UICONTROL Add]**.

Wenn mehrere Metriken verfolgt werden, werden sie durch ein kaufmännisches Und-Zeichen (`&`) im Tag verbunden, z. B. `ev_Property1=<Property1>&ev_Property2=<Property2>`.

>[!NOTE]
>
>Metriken, die dieser Liste hinzugefügt wurden, werden nirgendwo gespeichert oder in die [!UICONTROL Conversions]-Liste des Clients auf der Registerkarte [!UICONTROL Admin] integriert. Metriken werden jedoch automatisch zur Liste [!UICONTROL Conversions] des Kunden hinzugefügt, sobald Adobe Advertising Daten für eine Metrik erfasst. Dies geschieht, wenn das Konversions-Tag auf einer Seite implementiert wird und ein Endbenutzer eine Transaktion abschließt, die diese Seite öffnet.

**[!UICONTROL Include unique transaction IDs]:** (Optional) Enthält eine Transaktions-ID-Eigenschaft (`ev_transid=<transid>`) im Tag. Die Option ist standardmäßig ausgewählt.

Wenn Sie diese Option auswählen, muss der Advertiser nach Abschluss der Transaktion einen eindeutigen Wert für `<transid>` generieren (z. B. eine tatsächliche Auftrags-ID) und ihn an Adobe Advertising zurückgeben, z. B. `ev_transid=0123`. Adobe Advertising verwendet die Transaktions-ID, um doppelte Transaktionen mit derselben Transaktions-ID und demselben Eigenschaftswert zu eliminieren. Die Transaktions-ID darf keine kaufmännischen Und-Zeichen (`&`) enthalten, die als Parametertrennzeichen reserviert sind. Die Transaktions-ID ist in [dem [!UICONTROL Transaction Report]](/help/search-social-commerce/legacy-ui/reports/management/basic-advanced/transaction-report.md) enthalten, mit dem Sie Daten in Search, Social und Commerce mit den Daten des Advertisers validieren können.

Wenn die Daten keine eindeutige ID pro Transaktion enthalten, generiert Adobe Advertising weiterhin eine auf der Grundlage der Transaktionszeit.

>[!NOTE]
>
>Wenn Sie [Transaktions-ID-Feeds](/help/search-social-commerce/tracking/feed-transaction-id.md) mit Konversionsdaten für Offline-Konversionen senden, müssen Sie die Transaktions-ID (`ev_transid`) für den Online-Teil der Transaktion in den Feed-Daten für Offline-Teile der Transaktion übermitteln.

**[!UICONTROL Page is inside FB app]:** veraltet

**[!UICONTROL Segment users]:** veraltet

**[!UICONTROL JS Version]:** ([!DNL JavaScript] Tags only) Welche Version des zu erstellenden [!DNL JavaScript] Tags: *[!UICONTROL v2]* (Standard) oder *[!UICONTROL v3]*.

Siehe &quot;[Häufig gestellte Fragen zu Adobe Advertising-Konversions- und Seitenansichts-Tracking-Tags](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md)&quot;. Weitere Informationen zu den Unterschieden finden Sie unter.

## Implementieren von Konversionsverfolgungstags mit Adobe Experience Platform-Tags und der Adobe Advertising-Erweiterung

Sie können das Konversions-Tracking für Search, Social und Commerce mithilfe von Tags in Adobe Experience Platform einrichten. Tags stehen Adobe CX Enterprise-Kunden als integrierte Mehrwertfunktion zur Verfügung.

Die folgenden Aufgaben sind erforderlich, um Konversionsverfolgungstags für Suche, Social und Commerce über die Experience Platform-Benutzeroberfläche oder die Experience Platform-Datenerfassungs-Benutzeroberfläche zu konfigurieren. Vollständige Informationen und Anweisungen zum Konfigurieren von Tags finden Sie im Experience Platform Tags-Handbuch, beginnend mit der &quot;[Übersicht über Tags](https://experienceleague.adobe.com/de/docs/experience-platform/tags/home)&quot; und &quot;[Schnellstartanleitung](https://experienceleague.adobe.com/de/docs/experience-platform/tags/get-started/quick-start)&quot;.

>[!PREREQUISITES]
>
>Um die erforderliche Tag-Erweiterung zu installieren, fragen Sie Ihren Organisationsadministrator nach dem Zugriff auf Datenerfassungsfunktionen in der Benutzeroberfläche, einschließlich der Berechtigung `manage_properties`.

1. Installieren Sie in der Datenerfassungs-UI [&#128279;](https://experience.adobe.com/#/data-collection/) von Adobe Advertising die Erweiterung [&#128279;](https://experienceleague.adobe.com/de/docs/experience-platform/tags/ui/extensions/overview):

   1. Öffnen Sie in der entsprechenden Eigenschaft den Erweiterungskatalog und wählen Sie **Adobe Advertising** aus.

   1. Wählen Sie aus dem Pulldown-Menü **SSC** (für Suche, Social und Commerce) aus.

   1. Geben Sie im Feld **SSC UserID** die numerische Benutzer-ID für das Konto „Suche“, „Social“ und &quot;Commerce&quot; Ihres Unternehmens ein.

      Wenn Sie Ihre Benutzer-ID nicht kennen, wenden Sie sich an Ihr Adobe Account Team.

   1. Klicken Sie auf **Speichern**.

1. Erstellen Sie eine neue Regel (z. B. „form_completes„) zum Trigger des Konversions-Tags für Search, Social und Commerce:

   1. Im Abschnitt Ereigniskonfiguration :

      1. Select hat die folgenden Werte:

         **Erweiterung:** `Core`

         **Ereignistyp:** `Library Loaded (Page Top)`

      1. Klicken Sie auf **Änderungen beibehalten**.

   1. Im Abschnitt Bedingungskonfiguration :

      1. Geben Sie die folgenden Werte an:

         **Logiktyp:** `Regular`

         **Erweiterung:** `Core`

         **Bedingungstyp:** `Path Without Query String`

         **Gibt „true“ zurück, wenn der Pfad gleich ist:** Der Pfad, unter dem die Konversion verfolgt werden soll (z. B. `/form_complete`).

      1. Klicken Sie auf **Änderungen beibehalten**.

   1. Im Abschnitt Aktionskonfiguration :

      1. Geben Sie die folgenden Werte an:

         **Erweiterung:** `Adobe Advertising`

         **Aktionstyp:** `AMO Measurement`

         **Name der Konversionseigenschaft:** Der Name der Konversionseigenschaft (z. B. `form_completes`).

         **Wert:** Der numerische Wert der Konversionseigenschaft (z. B. `1` zum Nachverfolgen von ausgefüllten Formularen) oder ein vorhandenes [Datenelement](https://experienceleague.adobe.com/de/docs/experience-platform/tags/ui/data-elements) auswählen.

      1. Klicken Sie auf **Änderungen beibehalten**.

   1. Speichern Sie die Regel.

1. Veröffentlichen Sie die Änderungen.

>[!MORELIKETHIS]
>
>* [Über Adobe Advertising-Konversionsverfolgungstags](/help/search-social-commerce/tracking/conversion-tracking-advertising.md)
>* [Über die Tools zum Erstellen und Dekodieren von Tracking-Tags](tracking-tools-about.md)
>* [Häufig gestellte Fragen zu Konversions- und Seitenansichts-Tracking-Tags](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md)
>* [Format der JavaScript-Konversionsverfolgungstags Version 3](/help/search-social-commerce/tracking/format-conversion-tag-jsv3.md)
>* [Format der JavaScript-Konversionsverfolgungstags, Version 2](/help/search-social-commerce/tracking/format-conversion-tag-jsv2.md)
>* [Format der Tracking-Tags für die Bildkonvertierung](/help/search-social-commerce/tracking/format-conversion-tag-image.md)
>* [Das Adobe Advertising JavaScript-Konversionszuordnungs-Tag](/help/search-social-commerce/tracking/itp-conversion-mapping-tag.md)
>* [Über die Verwaltung der Konversionsmetriken eines Advertisers](/help/search-social-commerce/legacy-ui/admin/conversion-metrics/conversion-metric-about.md)
