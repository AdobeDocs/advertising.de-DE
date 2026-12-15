---
title: (Neue Benutzeroberfläche) Über Portfolios
description: Erfahren Sie, wie Portfolios Ziele, Prognosemodelle und Ausgabenverwaltung verwenden, um die Kampagnenleistung zu optimieren.
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 0%
---
# (Neue Benutzeroberfläche) Über Portfolios

*Beta-Funktion*

Ein Portfolio ist eine Reihe von Anzeigenkampagnen oder Anzeigensätzen, einschließlich der zugehörigen Keywords und Anzeigen, die Search, Social und Commerce gemeinsam verwalten, um ein einzelnes Geschäftsziel zu erreichen. Alle Kampagnen in einem Portfolio verwenden dieselbe Währung.

Einige Benutzerrollen können Portfolios erstellen und konfigurieren. Je nach Portfoliotyp können die Portfolioeinstellungen das Portfolioziel, die zugewiesenen Kampagnen, die Ausgabenstrategie, alle Gebotsbeschränkungen auf Portfolioebene und die Modellierungs- und Optimierungsparameter umfassen. Wenn Sie für Suche, Social und Commerce bereit sind, mit der Optimierung für ein Portfolio zu beginnen, ändern Sie den Status in „Optimiert“.

Sie können Portfolios optional in [Portfoliogruppen](portfolio-group-manage.md) gruppieren, damit Sie zusammengesetzte Daten für die gesamte Gruppe anzeigen können.

Einen Überblick über die Einrichtung und die laufende Verwaltung finden Sie unter &quot;[Überblick über das Starten und Verwalten von Portfolios](portfolio-launch-manage.md)&quot;. Eine Anleitung zur Bewertung der Ergebnisse und zur Anpassung der Strategien finden Sie unter [Überwachung und Verwaltung der Portfolioleistung](portfolio-monitor-manage-performance.md).“

## Funktionsweise von Portfolios {#how-portfolios-work}

### Der Ansatz der Portfoliotheorie {#portfolio-theory}

Wie ein Anlageportfolio kombiniert ein Werbeportfolio Assets mit unterschiedlichen Leistungsmerkmalen. Die Portfolio-Theorie verwendet mathematische Modelle, um den Gesamtrendite zu maximieren, indem sie das Risiko und die Rendite jedes Vermögenswerts abwägt. Search, Social und Commerce wendet diesen Ansatz mithilfe von KI-gesteuerten Modellen an, um die Kombination von Angeboten, Budgets und Bid-Strategie-Zielen über Kampagnen und ihre Bid-Units hinweg zu bewerten.

Im Gegensatz zu regelbasierten Ansätzen, die einzelne [Gebotseinheiten](/help/search-social-commerce/glossary.md#a-b) unabhängig bewerten, berücksichtigt ein Portfolioansatz, wie jede Gebotseinheit die Leistung des gesamten Portfolios beeinflusst.

Da Kampagnen und Gebotseinheiten unterschiedliche Beträge ausgeben oder unterschiedliche Renditen erzielen können, muss eine einzelne Gebotseinheit das Ziel des Portfolios nicht allein erfüllen. Beispielsweise kann ein Keyword höhere Kosten pro Transaktion aufweisen als das Portfolioziel, wenn sein Beitrag zusammen mit den anderen Gebotseinheiten dazu beiträgt, dass das Portfolio eine höhere Gesamtrendite erzielt und gleichzeitig das portfolioweite Ziel erreicht.

### Portfolio-Ziele {#portfolio-objectives}

Das Ziel spezifiziert die zu verfolgenden und zu optimierenden Konversionsmetriken und deren relative Gewichtung. Search, Social und Commerce verwenden diese Metriken zum Erstellen von Klick- und Umsatzmodellen und bewerten die Leistung anhand der gewichteten Gesamtkonversionen, die als *Zielwert* des Portfolios bezeichnet werden.

Ein Online-Magazin könnte beispielsweise grundlegende Online-Abonnements mit 20 USD, Premium-Online-Abonnements mit 40 USD und Print-Abonnements mit 30 USD bewerten. Die Gewichtungen von 1, 2 bzw. 1,5 stellen diese relativen Werte dar.

Das Ziel und die Ausgabenstrategie arbeiten zusammen: Das Ziel definiert, was maximiert werden soll, und die Ausgabenstrategie definiert das Budget oder das Leistungsziel, z. B. ein monatliches Budget oder ein Ziel für den ROI. Die Bid-Strategie der Kampagne bestimmt, welche Zielgruppentypen und -gewichte unterstützt werden. Sie können dasselbe Ziel für mehrere Portfolios mit jeweils einer eigenen Ausgabenstrategie verwenden.

Weitere Informationen finden Sie unter &quot;[Über Ziele](/help/search-social-commerce/goals/objectives/objective-about.md)&quot;.

### Klick mit Konversionen verknüpfen {#clicks-to-conversions}

Search, Social und Commerce verwendet Klick- und Konversionsdaten, um die Performance zu modellieren und Portfolioangebote, Kampagnenbudgets und Bid-Strategie-Ziele zu optimieren, die für den Portfoliotyp und die Campaign-Bid-Strategien gelten. Präzise Tracking- und vollständige Konversionsdaten sind für diese Modelle unerlässlich.

Tracking-Optionen finden Sie unter &quot;[Informationen zum Tracking für Search, Social und Commerce](/help/search-social-commerce/tracking/tracking-about.md)&quot;. Konversions- und Attributionsdaten, die über Integrationen bereitgestellt werden, finden Sie unter [Übersicht über [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)&quot; und [Übersicht über die Integration zwischen Adobe Advertising und  [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md).

## Optimierungsstufen und Unterstützung der Angebotsstrategie {#optimization-by-bid-strategy}

Die Optimierungsstufe bestimmt, wie Search, Social und Commerce das Portfolio verwalten. Die Bid-Strategie der Kampagne oder Anzeigengruppe bestimmt, welche Aktionen Search, Social und Commerce und das Anzeigennetzwerk ausführen.

### Optimierungsstufen {#portfolio-types}

* *Optimierung auf Kampagnenebene:* Search, Social und Commerce optimiert Kampagnenbudgets und Ziele für unterstützte Kosten pro Akquise (CPA) oder Rendite auf Werbeausgaben (ROAS) auf Kampagnenebene sowie Angebote für CPC-Kampagnen.

* *Optimierung auf Anzeigengruppenebene:* Search, Social und Commerce optimiert unterstützte CPA- oder ROAS-Ziele auf Anzeigengruppenebene. Kampagnenbudgets werden weiterhin auf Kampagnenebene verwaltet und Angebote können für CPC-Kampagnen optimiert werden.

* *Optimierung auf Keyword-Ebene:* Search, Social und Commerce optimieren Gebote und Kampagnenbudgets auf Keyword-Ebene. Dies ist die alte Optimierungsstufe.

Die Optimierung auf Kampagnen- und Anzeigengruppenebene kombiniert die Modelle „Suche“, „Social“ und &quot;Commerce&quot; mit den Angebotstechnologien der Werbenetzwerke. Bei intelligenten Gebotskampagnen steuert das Anzeigennetzwerk Auktionszeitgebote mithilfe von Signalen wie Suchbegriff, Sprache und Betriebssystem.

Die Optimierung auf Kampagnen- oder Anzeigengruppenebene wird auch dann empfohlen, wenn das Portfolio nur CPC-Kampagnen enthält. Konfigurationsdetails und Überlegungen zum Ändern der Optimierungsstufe finden Sie unter [Portfolio-Einstellungen](portfolio-settings.md).

### Wann eine Optimierung auf Kampagnen- oder Anzeigengruppenebene in Betracht gezogen werden sollte {#when-to-use}

Beachten Sie diese Optimierungsstufen bei:

* Die Performance eines Portfolios stagniert oder ist zurückgegangen.

* Sie möchten die intelligente Gebotsabgabe mit den vertrauten Steuerelementen für Suche, Social und Commerce testen.

* Sie möchten intelligente Gebote mit Automatisierung und Überwachung durch Dritte verwenden.

* Das Konto enthält viele Keywords mit breiter Übereinstimmung.

### Unterstützung nach Angebotsstrategie {#bid-strategy-support}

In der folgenden Tabelle sind die unterstützten Aktionen für jede Kampagnen- oder Anzeigengruppen-Bid-Strategie aufgeführt. Die Spalte Gebotseinheit identifiziert die unterstützte Optimierungsebene nach Anzeigennetzwerk. Portfolios mit einer Optimierung auf Kampagnen- und Anzeigengruppenebene können auch Keyword-Gebote für CPC-Kampagnen optimieren, sodass die Optimierungsebene des Portfolios und die Gebotseinheit einer einzelnen Kampagne nicht unbedingt identisch sind.

Für Kampagnen mit manueller CPC-Gebotsabgabe können Search, Social und Commerce Gebote direkt optimieren. Für Kampagnen mit automatisierter Gebotsabgabe steuert das Anzeigennetzwerk endgültige Gebote, während Search, Social und Commerce unterstützte Kampagnenbudgets und Gebotsstrategieziele optimieren können.

>[!NOTE]
>
>„Intelligente Gebote“ und „automatisierte Gebote“ werden oft synonym verwendet, sind aber nicht dasselbe. Smartes Bieten bezieht sich nur auf [!DNL Google Ads] und [!DNL Microsoft Advertising] automatisierte Gebotsstrategien, die das Gebot zur Versteigerungszeit verwenden, was bedeutet, dass das Werbenetzwerk zum Zeitpunkt jeder Versteigerung für Konversionen oder Konversionswerte optimiert.

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| Angebotsstrategie | Intelligente Gebote? | Keyword-/Produktgruppenebenenangebot? | Unterstützungsebene | Objektivtyp | Gebotseinheit | Was legt Adobe fest? | Was legt das Werbenetzwerk fest? |
|---|---|---|---|---|---|---|---|
| Manueller CPC ([!DNL Google Ads]-Option) | — | Ja | Erstellen, Bearbeiten, Optimieren | Ein einzelnes oder Ziel mit mehreren Eigenschaften mit beliebigem Gewichtungswert | Schlüsselwort + Übereinstimmungstyp + Kampagne | Keyword-Gebot, Kampagnenbudget, Gebotsanpassungswerte | Nicht zutreffend |
| ECPC (Enhanced CPC) | Ja | Ja | Erstellen, Bearbeiten, Optimieren | Ein einzelnes oder Ziel mit mehreren Eigenschaften mit beliebigem Gewichtungswert | Schlüsselwort + Übereinstimmungstyp + Kampagne | Keyword-Angebot, Kampagnenbudget | Passt Gebote in Echtzeit an |
| Klicks maximieren[^1] | — | — | Erstellen, Bearbeiten, Optimieren | Keine; wird nur für Klicks optimiert | Campaign | Kampagnenbudget | Passt Gebote in Echtzeit an, um Klicks innerhalb des Budgets zu maximieren |
| Konversionen maximieren<br>(mit oder ohne TCPA) | Ja | — | Erstellen, Bearbeiten, Optimieren | Einzelobjektiv mit einer Gewichtung von 1 | Kampagne oder Anzeigengruppe ([!DNL Google Ads])<br>Nur Kampagne ([!DNL Microsoft Advertising]) | Kampagnenbudget, Ziel-CPA beim Festlegen<br>TCPA kann eine eigenständige Bid-Strategie in [!DNL Microsoft Advertising] sein.) | Passt Gebote in Echtzeit an, um Bestellungen/Leads innerhalb des Budgets zu maximieren und so ein CPA-Ziel bei festgelegtem Ziel zu erreichen |
| Konversionswert maximieren<br>(mit oder ohne TROAS) | Ja | — | Erstellen, Bearbeiten, Optimieren | Ziel mit mehreren Eigenschaften mit einem beliebigen Gewichtungswert oder Ziel mit einer einzelnen Eigenschaft mit einem Gewichtungswert größer als 1 (zur Darstellung eines Geldwerts) | Kampagne oder Anzeigengruppe ([!DNL Google Ads])<br>Nur Kampagne ([!DNL Microsoft Advertising]) | Kampagnenbudget, Ziel-ROAS beim Festlegen<br>ROAS kann eine eigenständige Bid-Strategie in [!DNL Microsoft Advertising] sein) | Passt Gebote in Echtzeit an, um Umsatz/Gewinn innerhalb des Budgets zu maximieren und ein ROAS-Ziel bei der Zielsetzung zu erreichen |
| Ziel-Impression-Anteil | — | — | Erstellen, bearbeiten | Nicht zutreffend | Nicht zutreffend | K. A. - Kann keinem Portfolio zugewiesen werden | Passt Gebote in Echtzeit an ein Impression Share-Ziel an |

[^1]: Die Einstellung der [!UICONTROL Maximize Clicks]-Bid-Strategie im Werbenetzwerk ist nicht identisch mit dem Ziel [!UICONTROL Maximize Clicks] „Suchen“, „Social“ und &quot;Commerce&quot;. Wenn die Bid-Strategie [!UICONTROL Maximize Clicks] ist, sollten Sie sie nur einem Portfolio mit Optimierung auf Kampagnen- oder Anzeigengruppenebene zuweisen, nicht einem Portfolio mit Optimierung auf Schlüsselwortebene.

### Konversionsdatenanforderungen für die Optimierung auf Kampagnen- und Anzeigengruppenebene {#conversion-data}

Für Portfolios mit Optimierung auf Kampagnen- und Anzeigengruppenebene müssen Search, Social und Commerce und das Anzeigennetzwerk optimiert werden, um dieselben Konversionsmetriken zu verwenden. Die unterstützten Quellen hängen von den Kampagnen und Zielen im Portfolio ab. Wenden Sie sich an Ihr Adobe-Account-Team, wenn Sie sich nicht sicher sind, welche Quelle für Ihr Unternehmen am besten geeignet ist.

#### [!DNL Google Ads]-getrackte Konversionen {#google-conversions}

Für Portfolios mit Optimierung auf Kampagnen- und Anzeigengruppenebene, die nur [!DNL Google Ads] Kampagnen enthalten, können Sie ein Ziel verwenden, das nur [!DNL Google Ads] nachverfolgte Konversionen mit jeweils einer Gewichtung von 1 enthält. Die ausgewählten Konversionen müssen mit denen übereinstimmen, für die [!DNL Google Ads] die Kampagnen im Portfolio optimiert.

Verfügbare Metriken und Datensynchronisierungen finden Sie unter [[!DNL Google Ads] Konversionsdaten](/help/search-social-commerce/tracking/google-conversion-data.md).

#### [!DNL Microsoft Advertising]-getrackte Konversionen {#microsoft-conversions}

Für Portfolios mit Optimierung auf Kampagnen- und Anzeigengruppenebene, die nur [!DNL Microsoft Advertising] Kampagnen enthalten, können Sie ein Ziel verwenden, das nur [!DNL Microsoft Advertising] nachverfolgte Konversionen mit jeweils einer Gewichtung von 1 enthält. Die ausgewählten Konversionen müssen mit denen übereinstimmen, für die [!DNL Microsoft Advertising] die Kampagnen im Portfolio optimiert.

Verfügbare Metriken und Datensynchronisierungen finden Sie unter [[!DNL Microsoft Advertising] Konversionsdaten](/help/search-social-commerce/tracking/microsoft-conversion-data.md).

#### [!DNL Adobe] und andere First-Party-Konversionsdaten {#first-party-conversions}

Um Ziele zu verwenden, die von Adobe Advertising verfolgte Konversionen, [!DNL Adobe Analytics] verfolgte Standard- und benutzerdefinierte Metriken oder Konversionen aus First-Party-Unternehmens-Feeds zur Optimierung auf Kampagnen- und Anzeigengruppenebene enthalten, aktivieren Sie den Ziel-Upload.

Diese Portfolios können [!DNL Google Ads]- und [!DNL Microsoft Advertising]-Kampagnen mit CPC und unterstützten automatischen Gebotsstrategien sowie CPC-Kampagnen aus anderen Werbenetzwerken umfassen.

Informationen zu den Anforderungen für Setup- und Konversionsziele finden Sie unter &quot;[Hochladen von Zielen in Werbenetzwerke aktivieren](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)&quot;.

## Prognose und Modellierung {#forecasting-models}

Search, Social und Commerce verwenden Prognosemodelle, um die Kampagnenleistung auf verschiedenen Ausgabenebenen zu schätzen. Die Optimierungsfunktion nutzt diese Prognosen für Zuordnungsentscheidungen, und Simulationen helfen Ihnen dabei, potenzielle Änderungen auszuwerten, bevor Sie sie anwenden.

Die verfügbaren Modellierungsoptionen hängen vom Portfoliotyp ab. Konfigurationsdetails finden Sie unter &quot;[Portfolio-Einstellungen](portfolio-settings.md)&quot; und im Optimierungshandbuch, das in Search, Social und Commerce verfügbar ist.

### Prognosen der Gebotseinheiten {#bid-unit-forecasts}

Basierend auf der historischen Performance prognostiziert die Optimierungsfunktion Kosten, Traffic und Umsatz für Gebotseinheiten mit unterschiedlichen Ausgabenniveaus mithilfe von zwei Modelltypen:

* *Kostenmodelle* sagen das Angebot, das zum Gewinnen einer Auktion erforderlich ist, das Klick- oder Impressionsvolumen und die Kosten pro Klick (CPC) oder Kosten pro Tausend Impressionen (CPM) voraus, je nach dem, welcher Marketing-Kanal verwendet wird.

* *Umsatzmodelle* sagen die Konversionsrate und erwartete Rendite voraus, basierend auf Klick- oder Impressionsdaten und den Konversionsmetriken im Ziel des Portfolios.

Die Prognosequalität hängt von der Verfügbarkeit historischer Daten, der Fähigkeit zur Modellierung von Gebotseinheiten mit geringem Volumen und der Anpassungsfähigkeit an sich ändernde Bedingungen ab. Tail-Keywords erhalten oft weniger als einen Klick pro Tag und haben nur wenige eigene Daten. Search, Social und Commerce verwenden Finite-Mixture-Modelle, um Klick- und Umsatzdaten aus mehreren Gebotseinheiten zu gruppieren und ein gemeinsames Modell für diese Begriffe mit geringem Volumen zu erstellen.

Die Modelle werden täglich neu erstellt, um auf Veränderungen in Wettbewerb, Saisonabhängigkeit, Benutzerverhalten und Anzeigennetzwerkalgorithmen zu reagieren. Kampagnen-Targeting, Übereinstimmungstypen und Änderungen an Landingpages können sich auch auf die Leistung auswirken. Die Halbwertszeiten von Modellen steuern, wie stark aktuelle Daten gewichtet werden, und Datumsausschlüsse verhindern, dass atypische Daten die Prognosen beeinflussen.

Sie können einzelne Keyword-Prognosen unter &quot;[Details zur Portfolioleistung anzeigen](portfolio-details.md)&quot; untersuchen.

### Portfolio-Simulationen {#portfolio-simulations}

Prognosen auf Portfolio-Ebene, genannt *Simulationen*, schätzen den Zielkonflikt zwischen den Ausgaben und dem Geschäftsziel. Sie zeigen die erwarteten Kosten, Klicks, Zielwerte und Konversionsmetriken auf mehreren Ausgabenebenen sowie die entsprechenden Budgets oder Ziele. Verwenden Sie sie, um zu bewerten, wie viel Budget möglicherweise benötigt wird, um ein Leistungsziel zu erreichen, und um die Rendite zu ermitteln, die Sie mit diesem Budget erwarten.

Wöchentliche Simulationen verwenden die aktuellen Einstellungen des Portfolios. Benutzerdefinierte Simulationen können verschiedene Ausgabenstrategien und andere Einstellungen bewerten, ohne das Portfolio selbst zu ändern. Simulationsergebnisse sind Vorhersagen, keine Garantien.

Weitere Informationen und Anweisungen finden Sie unter &quot;[Über Simulationen](/help/search-social-commerce/plan/simulations/simulation-about.md)&quot; und &quot;[Ausführen und Herunterladen von Simulationen von der [!UICONTROL Portfolios]-Ansicht](portfolio-create-simulation.md)&quot;.

Für optimierte und aktive Portfolios mit demselben Ziel und derselben Währung verwendet [!UICONTROL Spend Planner] wöchentliche Simulationsdaten, um die optimale Budgetverteilung zu empfehlen. Siehe &quot;[Verwenden von [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)&quot;.

### Keyword-Lernen und -Exposition {#learning-and-exposure}

Lern- und Expositionsoptionen helfen beim Testen neuer oder zu wenig getesteter Gebotseinheiten, anstatt das gesamte Budget den etablierten Leistungsträgern zuzuweisen:

* *Das Lernen* verwendet [!UICONTROL Set Learning Budget], um einen Prozentsatz des Ausgabenziels des Portfolios zum Testen nicht gelernter Gebotseinheiten zuzuweisen. Diese Option gilt für die Optimierung auf Kampagnenebene und auf Legacy-Keyword-Ebene.

* *Null-Impression-Exposition* verwendet [!UICONTROL Manually manage zero impression bid units], um Angebote für CPC-Gebotseinheiten zu erhöhen, denen genügend Daten fehlen, um Kostenmodelle zu generieren, wobei bestimmte Inkremente, Intervalle und Gebotslimits verwendet werden. Die Ausgaben können das zugewiesene Lernbudget überschreiten.

### Intraday-Optimierung {#intraday-bidding}

Die Intraday-Optimierung reagiert auf Änderungen während des aktuellen Tages. Die verfügbaren Optionen hängen vom Portfoliotyp und den Kampagnen-Bid-Strategien ab:

* [!UICONTROL Enable Intraday Pacing] passt Kampagnenbudgets mehrmals täglich an, ohne das Ziel der täglichen Ausgaben des Portfolios dauerhaft zu ändern. Dies gilt für Portfolios mit Optimierung auf Kampagnen- und Anzeigengruppenebene, die nur [!DNL Google Ads] und [!DNL Microsoft Advertising] intelligente Gebotskampagnen enthalten.

* [!UICONTROL Enable Intraday Model And Optimize] ruft zusätzliche Klick- und Kostendaten ab, aktualisiert Modelle und passt Gebote nach Bedarf während des Tages an. Dies gilt für [!DNL Google Ads] und [!DNL Microsoft Advertising] Kampagnen in alten Portfolios auf Keyword-Ebene.

Informationen zu Ausführungszeiten finden Sie unter &quot;[Automatisierte Gebotszyklen für Portfolios](portfolio-automated-bid-cycles.md)&quot;.

### Kosten- und Umsatzmodell Halbwertszeiten {#model-half-lives}

Die Modell-Halbwertszeiten steuern, wie schnell die Modelle auf sich ändernde Marktbedingungen reagieren, indem sie jedes Kostenereignis oder jede Konversion nach ihrem Alter gewichten. Daten aus einer Halbwertszeit vor erhalten die Hälfte der neuesten Daten.

Beispielsweise erhält bei einer Halbwertszeit des Umsatzmodells von 30 Tagen der Umsatz von vor 30 Tagen 50 % des Gewichts des neuesten Umsatzes, und der Umsatz von vor 60 Tagen erhält 25 %. Eine kürzere Halbwertszeit reagiert schneller auf die jüngsten Änderungen; eine längere Halbwertszeit hat einen größeren Einfluss auf ältere Daten.

### Ausschließen von Datumsangaben aus Modellen {#exclude-model-dates}

Verwenden Sie [!UICONTROL Date Exclusions], um atypische oder fehlende Daten aus Kosten- oder Umsatzmodellen für das aktuelle Portfolio oder alle Portfolios im Konto auszuschließen. Durch das Entfernen eines Ausschlusses wird die Verwendung dieser Daten in den Modellen fortgesetzt.

Eine Anleitung zum Anpassen von Lerninhalten, Halbwertszeiten und Ausschlüssen finden Sie unter [Überwachen und Verwalten der Portfolioleistung](portfolio-monitor-manage-performance.md#adjust-modeling).

## Ausgabenverwaltung {#spend-management}

Die Optionen für die Ausgabenverwaltung hängen vom Portfoliotyp und den Angebotsstrategien der Kampagne ab.

### Ausgabenstrategien {#spending-strategies}

Ausgabenstrategien können den Zielwert optimieren, während versucht wird, einen bestimmten Betrag täglich, wöchentlich, monatlich oder entsprechend den Budgets für einzelne Tage der Woche oder des Monats auszugeben. Andere Strategien optimieren den Zielwert und versuchen dabei, einen ROI (Return on Investment), Kosten pro Transaktion (Cost per Transaction, CPT) oder ein marginales CPT-Ziel zu erreichen. Für Leistungszielstrategien können Sie die Ziele für minimale und maximale tägliche Ausgaben konfigurieren.

### Optimierte Kampagnenbudgets {#campaign-budgets}

Search, Social und Commerce können die individuellen Kampagnenbudgetgrenzen automatisch anpassen, um die Ausgaben im gesamten Portfolio zu verwalten. Es werden die täglichen Kampagnenausgaben anhand der historischen Leistung und der Gebotslandschaft geschätzt. Sie können ein Mindest-Kampagnenbudget und einen Multiplikator für prognostizierte Ausgaben angeben.

Das für das Werbenetzwerk festgelegte Kampagnenbudget ist der größere der folgenden Werte:

* Prognostizierte Kampagnenausgaben multipliziert mit dem konfigurierten Multiplikator.

* Das Kampagnenbudget-Minimum.

### Netzwerk-Ausgabenanteil {#network-spend-share}

Für Portfolios mit Kampagnen in mindestens zwei unterstützten Werbenetzwerken setzt [!UICONTROL Network spend share] minimale und maximale Budgetanteile nach Netzwerk. Sie unterstützt tägliche, wöchentliche, Wochentags, monatliche und monatliche Ausgabenstrategien und ist nur verfügbar, wenn [!UICONTROL Manually set campaign budget limits] deaktiviert ist.

Wenn „Suche“, „Social“ und &quot;Commerce&quot; Kampagnenbudgets automatisch anpassen, bewegen sich Netzwerk-Ausgabenbeschränkungen innerhalb der konfigurierten Kampagnenbudgetmultiplikator- und Mindestbudgeteinstellungen für Kampagnen.

### Optimierte Angebotsanpassungen für CPC-Kampagnen {#bid-adjustments}

Für geeignete CPC-Kampagnen in optimierten Portfolios können Search, Social und Commerce Gebote automatisch nach Gerät, unterstützten Zielgruppenzielen auf Kampagnen- oder Anzeigengruppenebene und [!DNL Google Ads] Standortzielen auf Kampagnenebene anpassen.

Zielgruppen- und Standortausschlüsse werden nicht optimiert. Jeder Anpassungstyp wird separat anhand der Leistungsdaten für das entsprechende Anzeigennetzwerk berechnet. Anpassungen werden normalerweise während [täglicher Gebotszyklen](portfolio-automated-bid-cycles.md) oder häufiger aktualisiert, wenn die Intraday-Optimierung angewendet wird.

### Markendarstellung {#brand-awareness}

Markenschlüsselwörter können Konversionen nach einem späteren Klick auf ein Nicht-Markenschlüsselwort unterstützen, auch ohne eine direkte Konversionsgutschrift zu erhalten. Prüfen Sie Konversionspfade, um Begriffe zu identifizieren, die eine größere Offenlegung rechtfertigen könnten. Bei geeigneten Gebotseinheiten in optimierten alten Portfolios auf Keyword-Ebene können Einschränkungen die Markenerfahrung unterstützen, aber die Gebotsentscheidungen des Optimierers überschreiben. Auswertungsanleitungen finden Sie unter &quot;[Überwachung und Verwaltung der Portfolioleistung](portfolio-monitor-manage-performance.md#brand-strategy)&quot;.

## Portfolio-Status {#portfolio-status}

Ein Portfolio kann die folgenden Status aufweisen:

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## Die Ansicht [!UICONTROL Portfolios]

Die Ansicht [!UICONTROL Portfolios] listet alle vorhandenen Portfolios in der gefilterten Ansicht mit anpassbaren Leistungsdaten auf. Sie können [die Spalten innerhalb der Ansicht anpassen](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) und Daten so filtern, dass bestimmte Portfolios [&#x200B; aus der Symbolleiste &#x200B;](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) oder aus der [Spaltenüberschrift &#x200B;](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md) einbezogen werden.

### Verfügbare Aktionen {#available-actions}

* [Portfolio erstellen](portfolio-create.md)

* [Duplizieren eines Portfolios](portfolio-duplicate.md)

* Einstellungen bearbeiten:

  * [Portfolio umbenennen](portfolio-rename.md)

  * [Vollständige Portfolioeinstellungen bearbeiten](portfolio-edit.md)

  * Bearbeiten Sie einige Einstellungen, einschließlich des Portfoliostatus, direkt innerhalb der Zeile Portfolio .

  * [Massenbearbeitung von Portfolioeinstellungen mithilfe von Bulksheet-Dateien](portfolio-bulksheets.md)

* Schlüsseln Sie die Werbenetzwerke, Konten, Kampagnen, Anzeigengruppen und Anzeigen im Portfolio auf und schlüsseln Sie optional die Schlüsselwörter für eine enthaltene Kampagne auf. Klicken Sie zunächst auf den Portfolionamen. Die Informationen werden zuerst nach Anzeigennetzwerk in der gefilterten Ansicht [!UICONTROL Networks] aufgelistet. Klicken Sie auf ein Werbenetzwerk, um die enthaltenen Konten in der gefilterten Ansicht [!UICONTROL Accounts] anzuzeigen, oder klicken Sie auf ein Konto, um die Kampagnen in der gefilterten Ansicht [!UICONTROL Campaigns] anzuzeigen usw.

  Um eine Liste der Schlüsselwörter in der Ansicht [!UICONTROL Keywords] in der gefilterten Ansicht [!UICONTROL Campaigns] zu öffnen, klicken Sie auf den Wert in der Spalte [!UICONTROL Keywords].

* Öffnen Sie eine Liste aller Einschränkungen für das Portfolio, einschließlich Einschränkungsebene und -typ. Um die Einschränkungsliste anzuzeigen, klicken Sie auf [!UICONTROL Yes] in der Spalte [!UICONTROL Constraints]. Diese Option ist verfügbar, wenn ein Portfolio oder seine zugehörigen Kampagnen und untergeordneten Kampagnenentitäten mit allen Einschränkungen konfiguriert sind, die sich auf die Ausgaben auswirken (einschließlich Netzwerk, Kampagnenbudget, Ziel, CPC-Beschränkungen oder Einschränkungen der Gebotseinheiten).

* [Anzeigen eines Leistungsdiagramms für alle Portfolios in der Ansicht](portfolio-view-performance-graph.md)

* [Anzeigen von Portfolioleistungsdetails](portfolio-details.md)

* [Benutzerdefinierte Simulation ausführen oder wöchentliche Simulationen herunterladen](portfolio-create-simulation.md)

* [Anzeigen des Änderungsverlaufs eines Portfolios](portfolio-view-change-history.md)

* [Daten in der Ansicht [!UICONTROL Portfolios] herunterladen](portfolio-view-report.md)

* [Portfolio zu einer Portfoliogruppe hinzufügen und Portfoliogruppen verwalten](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [Überblick über das Starten und Verwalten von Portfolios](portfolio-launch-manage.md)
>* [Portfolioleistung überwachen und verwalten](portfolio-monitor-manage-performance.md)
>* [Portfolio erstellen](portfolio-create.md)
>* [Portfolio duplizieren](portfolio-duplicate.md)
>* [Portfolio bearbeiten](portfolio-edit.md)
>* [Datenansichtsberichte aus der Ansicht [!UICONTROL Portfolios] verwalten](portfolio-view-report.md)
