---
title: '[!DNL ChatGPT Ads] Kampagneneinstellungen'
description: Verweisen Sie auf die Einstellungen für [!DNL ChatGPT Ads] Kampagnen.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] Kampagneneinstellungen

*Anzeigen in [!DNL ChatGPT] sind eine Pilotfunktion von[!DNL OpenAI]*

## Registerkarte [!UICONTROL Basic Settings]

*Nur neue Kampagnen*

**[!UICONTROL Network]:** Das Anzeigennetzwerk.

**[!UICONTROL Account]:** Das Netzwerkkonto der Anzeige.

**[!UICONTROL Campaign Type]:** Ort, an dem Anzeigen geschaltet werden: Die einzige Option ist *[!UICONTROL Standard]*, Anzeigen in [!DNL ChatGPT] anzuzeigen.

## Registerkarte [!UICONTROL Campaign Details]

**[!UICONTROL Campaign Name]:** Ein Kampagnenname, der im Konto eindeutig ist.

**[!UICONTROL Status]:** Der Anzeigestatus der Kampagne: *Aktiv* oder *Angehalten*. Der Standardwert für neue Anzeigenkampagnen ist *Aktiv*.

**[!UICONTROL Objective]:** Das Kampagnenziel: *[!UICONTROL Reach]*, *[!UICONTROL Clicks]* oder *[!UICONTROL Conversions]*. Das Ziel bestimmt die verfügbaren Gebotsoptionen für [Anzeigengruppen](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md): Ziel-CPC-Gebote werden für Klicks unterstützt, und Ziel-CPA-Gebote werden für Konversionen unterstützt. Target-CPC- und Target-CPA-Gebote sind für REACH-Kampagnen nicht verfügbar. Nach dem Speichern der Kampagne kann das Ziel nicht mehr geändert werden.

**[!UICONTROL Billing Event]:** (Kampagnen mit dem Ziel [!UICONTROL Conversions]) Ob eine Anrechnung basierend auf *[!UICONTROL Impressions (CPM)]* oder *[!UICONTROL Clicks (CPC)]* erfolgt. Der Standardwert für neue Kampagnen ist *[!UICONTROL Impressions (CPM)]*. Das Ziel bestimmt, wofür die Kampagne optimiert wird. Das Abrechnungsereignis bestimmt, wie Sie belastet werden.

**[!UICONTROL Conversion events]:** Vorhandene Konversionsereignisse für das Konto, das mit der Kampagne verknüpft werden soll:

* Wählen Sie für eine neue Kampagne mit dem Ziel *[!UICONTROL Conversions]* genau ein Ereignis aus. Sie können das Ereignis nach dem Speichern der Kampagne nicht mehr ändern.

* Für Kampagnen mit dem Ziel *[!UICONTROL Clicks]* oder *[!UICONTROL Reach]* können Sie optional mehrere Ereignisse auswählen.

Sie können [ein Konversionsereignis erstellen](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) unter [!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads]. Um die Leistung anzuzeigen, [fügen Sie der Kampagnenansicht Konversionsmetriken hinzu](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

**[!UICONTROL Location Targets]:** Unterstützte geografische Benutzerstandorte, die als Ziele einbezogen oder von der Kampagne ausgeschlossen werden sollen. Standardmäßig werden alle unterstützten Speicherorte als Zielgruppen ausgewählt.

* Um alle Standorte auszuwählen, wählen Sie keine Standorte aus.

* Um eine Position und ihre untergeordneten Positionen einzubeziehen, klicken Sie einmal auf den angrenzenden Kreis.

* Um eine Position und die untergeordneten Positionen auszuschließen, klicken Sie zweimal auf den angrenzenden Kreis.

* Um einen Standort in seine Unterkomponenten (z. B. die Regionen, Gebiete oder Städte) zu erweitern, klicken Sie auf den Standortnamen.

* Um nach einem Speicherort zu suchen, geben Sie mindestens die ersten drei Zeichen des Speicherorts in das Eingabefeld ein oder fügen Sie sie ein.

**[!UICONTROL Platform Targets]:** (Optional) Die Geräteplattformen, auf denen Anzeigen ausgeführt werden können: *[!UICONTROL Android app]*, *[!UICONTROL Android web]*, *[!UICONTROL Desktop web]*, *[!UICONTROL iOS app]* und *[!UICONTROL iOS web]*. Standardmäßig sind alle Plattformen ausgewählt. Um das Targeting einzuschränken, entfernen Sie die Plattformen, die Sie nicht ins Visier nehmen möchten. Es muss mindestens eine Plattform als Ziel ausgewählt werden.

**[!UICONTROL Landing Page Suffix]:** (Optional) Alle Parameter, die an das Ende der Landingpage-URLs angehängt werden sollen, um Informationen zu verfolgen. Beispiel: `param1=value1&param2=value2`.

**[!UICONTROL Include audience]:** (Optional) Vorhandene [benutzerdefinierte Zielgruppen](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) für das Konto, dessen Benutzer berechtigt sind, Anzeigen in der Kampagne zu sehen. Nur Zielgruppen, die bereit sind und mindestens 25.000 übereinstimmende Benutzer haben, können ausgewählt werden. Die Zielgruppengrößen werden als Bereiche, nicht als exakte Zahlen angezeigt.

**[!UICONTROL Exclude audience]:** (Optional) Vorhandene [benutzerdefinierte Zielgruppen](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) für das Konto, dessen Benutzer keine Anzeigen in der Kampagne sehen sollten. Nur Zielgruppen, die bereit sind, können ausgewählt werden. Fertige Zielgruppen mit weniger als 25.000 übereinstimmenden Benutzern können ausgeschlossen werden, obwohl sie nicht eingeschlossen werden können.

Zielgruppen, die noch verarbeitet werden, keine übereinstimmenden Benutzer haben oder bei denen die Verarbeitung fehlgeschlagen ist, sind nicht für die Aufnahme oder den Ausschluss verfügbar.

**[!UICONTROL Budget type]:** Der Typ des Kampagnenbudgets: *[!UICONTROL Daily budget]* oder *[!UICONTROL Campaign total budget]*. Der Budgettyp kann nach dem Speichern der Kampagne nicht mehr geändert werden.

**[!UICONTROL Budget]:** Das Budget für den angegebenen Budgettyp in der Währung des Kontos. Das Minimum ist 25 für ein tägliches Budget oder 100 für ein Kampagnen-Gesamtbudget.

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## Registerkarte [!UICONTROL Campaign Tracking]

**[!UICONTROL Enable Tracking]:** Ob das auf Landingpage-Suffix basierende Tracking für die Kampagne über [!UICONTROL Search, Social, & Commerce Tracking] aktiviert werden soll. Für neue Kampagnen wird zunächst die Tracking-Einstellung des Kontos verwendet. Sie können die Einstellung für eine einzelne Kampagne ändern.

Um Kampagnendaten an [!DNL Adobe Analytics] zu senden, wählen Sie auch die Report Suites auf der Registerkarte [[!UICONTROL Set up Adobe Analytics] in den Kontoeinstellungen](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics) aus.

>[!MORELIKETHIS]
>
>* [Kampagnen verwalten](campaign-manage.md)
>* [Erstellen eines [!DNL ChatGPT Ads] Pixels](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [Konversionsereignis erstellen [!DNL ChatGPT Ads] &#x200B;](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
