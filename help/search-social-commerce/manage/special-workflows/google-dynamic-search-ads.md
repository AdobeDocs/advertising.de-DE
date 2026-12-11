---
title: Implementieren von [!DNL Google Ads] dynamischen Suchanzeigen
description: Erfahren Sie mehr über den Workflow zum Einrichten von [!DNL Google Ads] dynamischen Suchanzeigen.
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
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
source-wordcount: '599'
ht-degree: 0%
---
# Implementieren von [!DNL Google Ads] dynamischen Suchanzeigen

*[!DNL Google Ads]Nur-Suche-Kampagnen mit Tracking auf Kreativ- oder Keyword- und Kreativebene*

Dynamische Suchanzeigen verwenden Inhalte von Ihrer Website anstelle von Keywords, um zu entscheiden, wann Ihre Anzeigen angezeigt werden sollen. Sie können die Seiten in Ihren Websites definieren, deren Inhalt für das Targeting Ihrer dynamischen Suchanzeigen verwendet wird, indem Sie entweder separate dynamische Suchziele für die Anzeigengruppe einrichten oder eine Einstellung auf Kampagnenebene auswählen, um Ihre Anzeigen anhand Ihrer Website-Inhalte auszurichten.

Sie können dynamische Suchanzeigen entweder einzeln oder mithilfe von Bulksheets einrichten. Die folgenden Anweisungen enthalten Links zum Erstellen einzelner Entitäten.

## Schritte zum Einrichten von [!DNL Google Ads] dynamischen Suchanzeigen

1. [Kampagne erstellen](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) für dynamische Suchanzeigen:

   1. Legen Sie auf der Registerkarte [!UICONTROL Budget Options] zunächst das Kampagnenbudget auf 10 % Ihrer täglichen Ausgaben für Suchkampagnen fest.

      Sie können das Budget später erhöhen, nachdem die Anzeigen ihren Wert bewiesen haben.

   1. (Wenn [!DNL Google Ads] Ihre dynamischen Suchanzeigen basierend auf dem Inhalt Ihrer Website anzeigen soll) Geben Sie auf der Registerkarte [!UICONTROL DSA Options] die Stammdomäne in **[!UICONTROL Website Domain]** und die Sprache für die Domain in **[!UICONTROL DSA Language]** an.

      >[!NOTE]
      >
      >Ihre Domain muss vom organischen Suchindex [!DNL Google Ads] indiziert sein, damit sie als Ziel ausgewählt werden kann. Wenn die Domain Seiten in mehreren Sprachen enthält und Sie alle ansprechen möchten, erstellen Sie für jede Sprache eine separate Kampagne.

      Wenn Sie Ihre Website-Domain nicht zum Targeting Ihrer Anzeigen verwenden, erstellen Sie für jede Anzeigengruppe dynamische Suchziele (siehe Schritt 4). Sie können die Ziele [einzeln](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) oder mithilfe von [Bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md) erstellen.

   1. Legen Sie auf der Registerkarte [!UICONTROL Basic Settings] **[!UICONTROL Campaign Type]** auf **[!UICONTROL Search Network Only]** fest (nicht das Anzeigennetzwerk).

   1. (Optional) Schließen Sie Schlüsselwörter in **[!UICONTROL Negative Keywords]** auf der Registerkarte [!UICONTROL Additional Campaign Information] aus.

   1. (Optional) Konfigurieren Sie auf der Registerkarte [!UICONTROL URL Options] eine **[!UICONTROL Tracking Template]** auf Kampagnenebene, wodurch die Tracking-Vorlage auf Kontoebene überschrieben wird, aber auf den niedrigeren Ebenen überschrieben werden kann.

      (Werbetreibende mit Adobe Analytics ohne Server-seitiges Tracking) Wenn Sie das Tracking für den Daten-Feed von Search, Social und Commerce in [!DNL Analytics] einbeziehen möchten, fügen Sie den AMO-ID-Trackingcode auf Kontoebene [!UICONTROL Landing Page Suffix] hinzu, wodurch der Code an die endgültige URL angehängt wird. Suffixe der unteren Ebene überschreiben das Suffix auf Kontoebene, also schließen Sie die AMO-ID in jedes überschreibende Suffix ein. Siehe &quot;[Adobe Advertising-IDs, die von [!DNL Analytics]](/help/integrations/analytics/ids.md) verwendet werden.“

1. [Erstellen einer Anzeigengruppe](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) innerhalb der Kampagne, einschließlich der folgenden Schritte:

   1. Auf der Registerkarte [!UICONTROL Ad Group Details] **[!UICONTROL Ad Group Type]** auf **[!UICONTROL Search Dynamic]** setzen.

   1. Legen Sie auf der Registerkarte [!UICONTROL Budget Options] den Standardwert **[!UICONTROL Bid]** für alle Anzeigen fest.

      Sie können das Standardangebot für einzelne dynamische Suchziele überschreiben, wenn Sie sie konfigurieren.

   1. (Optional) Konfigurieren Sie auf der Registerkarte [!UICONTROL URL Options] eine **[!UICONTROL Tracking Template]** auf Anzeigengruppenebene, die alle Tracking-Vorlagen auf höheren Ebenen überschreibt, aber auf Anzeigenebene überschrieben werden kann.

1. [Erstellen Sie jede dynamische Suchanzeige](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) innerhalb der Anzeigengruppe.

   Select erstellt das Netzwerk, das Konto, die Kampagne, die Anzeigengruppe und den Anzeigentyp in [!UICONTROL Basic Settings] und gibt dann die [erweiterten Einstellungen für dynamische Suchanzeigen](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md) an.

   [!DNL Google Ads] generiert für jede Anzeige dynamisch die Überschrift, die Anzeige-URL und die Landingpage-URL. Optional können Sie Umleitungen und Tracking zur Anzeigenebene **[!UICONTROL Tracking Template]** in [!UICONTROL Tracking URL] hinzufügen, wodurch Tracking-Vorlagen auf höheren Ebenen überschrieben werden.

1. (Erforderlich, wenn Stammdomain und Sprache für die Domain auf der Registerkarte [!UICONTROL DSA Options] der Kampagneneinstellungen nicht enthalten sind; andernfalls optional) [Erstellen dynamischer Suchziele](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) für die Anzeigengruppe. Sie können das Gebot auf Anzeigengruppenebene optional mit Geboten auf Zielgruppenebene überschreiben.

   Die Ziele definieren, ob das Anzeigennetzwerk alle oder eine Teilmenge der Seiten auf Ihrer Website verwendet, um Ihre dynamischen Suchanzeigen gezielt anzusprechen. Um die Leistung optimal zu verfolgen, konfigurieren Sie Ihre Kampagne mit einer Anzeigengruppe pro dynamischem Suchziel und schließen Sie eine Anzeigengruppe ein, die alle Kriterien berücksichtigt.

1. Bearbeiten Sie bei Bedarf die Kampagneneinstellungen[&#128279;](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit), um das Kampagnenbudget anzupassen und den Traffic zu verfeinern, indem Sie zusätzliche Keywords aus der Kampagne ausschließen.
