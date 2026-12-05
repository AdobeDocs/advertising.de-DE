---
title: Leistungsbasierte Empfehlungen für Standardanzeigen
description: Überprüfen und laden Sie leistungsbasierte Empfehlungen in Adobe Advertising Creative herunter, generieren Sie flexible HTML5-Anzeigenvarianten und weisen Sie Erlebnissen neue Anzeigen zu.
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# Leistungsbasierte Empfehlungen für Standardanzeigen

*Beta-Funktion*

Die Funktion **[!UICONTROL Recommendations]** bietet Vorschläge zum Ändern einzelner Anzeigenelemente wie Überschriften, CTAs und Hintergrundbilder in Standardanzeigen, die in Ihren Erlebnissen verwendet werden. Überprüfen Sie die Empfehlungen und ihre voraussichtlichen Auswirkungen auf Ihre wichtigsten Leistungsindikatoren (KPIs) und verwenden Sie dann [!UICONTROL Ad Variations Generator], um neue Varianten der auswählbaren flexiblen HTML5-Display-Kreativen zu erstellen.

Recommendations helfen Ihnen bei der Entscheidung, welche Anzeigeninhalte geändert werden sollen. Sie ändern nicht automatisch Ihre vorhandenen Anzeigen oder ersetzen die [Kreativ-Rotations- und Optimierungseinstellungen](experience-about.md#ad-serving-and-optimization), die bestimmen, welche Anzeigen geschaltet werden.

>[!NOTE]
>
>Die prognostizierte Wirkung ist eine Schätzung und keine Garantie für eine verbesserte Kampagnenleistung.

## Verfügbarkeit {#availability}

Die Funktion **[!UICONTROL Recommendations]** muss für Ihr Konto aktiviert sein. Die Spalte **[!UICONTROL Recommendations]** ist sowohl in der Karten- als auch in der Tabellenansicht von **[!UICONTROL Experiences]** für Benutzende mit Zugriff auf die Funktion verfügbar, unabhängig davon, ob **[!UICONTROL Metrics]** aktiviert ist oder nicht.

Für flexible HTML5-Display-Kreative ist eine auf Empfehlungen basierende Anzeigengenerierung verfügbar. Für ein Erlebnis mit Entscheidungsbaum-Targeting muss das ausgewählte Bundle mindestens ein flexibles kreatives Element enthalten. Für ein Erlebnis ohne Targeting mit Entscheidungsbäumen muss der ausgewählte Kreative flexibel sein.

Sie können Empfehlungen für andere Standardkreative überprüfen, wenn Empfehlungen verfügbar sind, aber Sie können den empfehlungsbasierten Generator nicht für eine Auswahl öffnen, die keine flexiblen Kreativen enthält. Empfehlungen für dynamische Anzeigen werden derzeit nicht unterstützt.

## Empfehlungen anzeigen {#view-recommendations}

1. Klicken Sie im Hauptmenü auf **[!UICONTROL Creative]** > **[!UICONTROL Experiences]**.

1. Klicken Sie in der Spalte **[!UICONTROL Recommendations]** für das Erlebnis auf das Informationssymbol.

   Die Zusammenfassung zeigt die Gesamtzahl der Recommendations, die Zählungen von **[!UICONTROL Addressed]** und **[!UICONTROL Open]** und bis zu drei Bundles oder Kreativen mit den offensten Recommendations.

1. Klicken Sie auf **[!UICONTROL View all recommendations]**.

   Die Ansicht „Recommendations“ wird geöffnet, wobei die Registerkarte **[!UICONTROL Overall]** ausgewählt ist. Hier werden die Zusammenfassungszahlen und die prognostizierte Wirkung des KPIs angezeigt, gefolgt von Empfehlungen, die entsprechend der Erlebnisstruktur organisiert sind:

   * **Erlebnisse beim Targeting mit Entscheidungsbäumen:** Jede **[!UICONTROL Target]** Gruppe stellt eine Zielgruppenverzweigung dar und enthält Zeilen für ihre kreativen Bundles.

   * **Erlebnisse ohne Targeting mit Entscheidungsbaum:** Jede **[!UICONTROL Tag]** Gruppe stellt ein Anzeigen-Tag dar und enthält Zeilen für die Kreativen.

1. Erweitern Sie ein Bundle oder eine kreative Zeile, um die Empfehlungen zu überprüfen.

   Jede Zeile enthält die Anzahl der Empfehlungen und Leistungsmetriken wie Impressionen, Klicks, CTR sowie Clickthrough- und View-Through-Konversionen. Zu den Empfehlungen gehören die vorgeschlagene Änderung und die projizierte Steigerung, die als Bereich angezeigt werden kann, wenn die betroffenen Kreativen unterschiedliche Auswirkungswerte haben.

1. (Optional) Klicken Sie auf **[!UICONTROL Show more]** neben einer abgeschnittenen Empfehlung, um den vollständigen Text zu lesen. Klicken Sie auf **[!UICONTROL Show less]**, um sie zu reduzieren.

>[!NOTE]
>
>Wenn ein Erlebnis keine offenen Empfehlungen hat, ist **[!UICONTROL View all recommendations]** deaktiviert. Die Zusammenfassung gibt an, ob die Empfehlungen noch nicht verfügbar sind oder alle Empfehlungen befolgt wurden.

## Empfehlungen herunterladen {#download-recommendations}

1. [Empfehlungsansicht öffnen](#view-recommendations).

1. Führen Sie einen der folgenden Schritte aus:

   * Um Empfehlungen für das gesamte Erlebnis herunterzuladen, klicken Sie in der Kopfzeile auf **[!UICONTROL Download]**.

   * Um Empfehlungen für eine Targeting-Verzweigung oder ein Anzeigen-Tag herunterzuladen, klicken Sie auf das Download-Symbol für diese Gruppe.

   Die Empfehlungen werden als CSV-Datei heruntergeladen.

## Erstellen von Anzeigenvarianten aus Empfehlungen {#generate-variations}

### Generator öffnen {#open-generator}

1. [Empfehlungsansicht öffnen](#view-recommendations).

1. Klicken Sie neben dem entsprechenden Bundle oder Kreativ auf **[!UICONTROL Apply Recommendations]**.

   Die [!UICONTROL Ad Variations Generator] wird mit dem kreativen Quellkontext geöffnet. Bei Erlebnissen mit Entscheidungsbaum-Targeting wird die Sitzung auf die ausgewählte Zielgruppenverzweigung und das ausgewählte Bundle beschränkt. Für Erlebnisse ohne Targeting mit Entscheidungsbäumen wird der Bereich auf das ausgewählte Anzeigen-Tag und die Kreativität beschränkt.

   >[!NOTE]
   >
   >Wenn **[!UICONTROL Apply Recommendations]** deaktiviert ist, halten Sie den Cursor über die Schaltfläche, um den Grund anzuzeigen. Die Auswahl enthält möglicherweise keine flexiblen Kreativen, oder die zum Öffnen des Generators erforderlichen Targeting-Details sind möglicherweise nicht verfügbar. Ein pausiertes Bundle allein verhindert nicht, dass Varianten erzeugt werden.

### Empfehlungen von Select und Apply {#apply-recommendations}

1. Klicken Sie im Bedienfeld &quot;**[!UICONTROL AI Assistant]**&quot; auf &quot;**[!UICONTROL Show me all the recommendations]**&quot; oder geben Sie eine Anforderung in das Feld „Chat“ ein.

   Sie können auch auf **[!UICONTROL Show me recommendations for specific creative]** klicken, um eine Anfrage für einen einzelnen Kreativen zu starten.

1. Überprüfen Sie die Checkliste für Empfehlungen. Jede Empfehlung zeigt das Werbeelement, die vorgeschlagene Änderung, die Auswirkungen des KPIs und die betroffenen Größen. Nicht-englische Varianten beinhalten die Sprache.

   Empfehlungen mit der Beschriftung **[!UICONTROL Out of scope]** sind sichtbar, können jedoch nicht ausgewählt werden.

1. Überprüfen Sie die ausgewählten Kontrollkästchen und deaktivieren Sie alle Empfehlungen, die Sie nicht anwenden möchten. Empfehlungen im Umfang in einer neuen Checkliste sind standardmäßig ausgewählt.

1. Klicken Sie auf **[!UICONTROL Apply selected]**.

   Die ausgewählten Empfehlungen werden an den KI-Assistenten gesendet, um Anzeigenvarianten zu generieren. Überprüfen Sie die resultierenden Konzepte und Varianten auf der Arbeitsfläche.

1. (Optional) Verfeinern Sie die Ergebnisse, indem Sie Folgeanfragen im Chat senden. Verwenden Sie die **[!UICONTROL Add to chat]**-Aktion, um auf ein bestimmtes Konzept oder eine bestimmte Variante zu verweisen.

   Informationen zu allgemeinen Arbeitsflächen- und Bearbeitungssteuerelementen finden Sie unter [Standardanzeigen in Creative Studio verwalten](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads). In empfehlungsbasierten Sitzungen können Sie ein Konzept löschen, aber die Aktion **[!UICONTROL Delete]** ist nicht für einzelne Varianten verfügbar. Das Speichern unterscheidet sich auch, wie unten beschrieben.

### Feedback geben oder Empfehlungen wiederherstellen {#recommendation-feedback}

* Um eine Empfehlung als hilfreich zu markieren, halten Sie den Cursor über der Empfehlung und klicken Sie auf die Schaltfläche mit den Daumen nach oben . Dieses zeichnet Feedback auf, es erzeugt und aktiviert keine Anzeigen.

* Um eine Empfehlung auszublenden, halten Sie den Cursor über der Empfehlung und klicken Sie auf die Schaltfläche mit den abwärts gerichteten Daumen. Die Anfrage wird an den KI-Assistenten gesendet.

* Wenn eine Checkliste ausgeblendete Empfehlungen mit einer **[!UICONTROL Restore selected]**-Aktion anzeigt, wählen Sie optional die wiederherzustellenden Empfehlungen aus und klicken Sie auf **[!UICONTROL Restore selected]**.

Nachdem Sie Empfehlungen angewendet oder eine weitere Chat-Nachricht gesendet haben, werden frühere Checklisten schreibgeschützt. Verwenden Sie die aktuelle Checkliste, um Empfehlungen auszuwählen.

## Speichern und Zuweisen der generierten Anzeigen {#save-and-assign}

>[!IMPORTANT]
>
>Durch das Speichern der generierten Anzeigen werden neue Kreative in der Kreativbibliothek erstellt. Die neuen Kreativen oder Bundles werden nicht automatisch dem Erlebnis zugewiesen. Führen Sie die entsprechenden Zuweisungs- und Optimierungsschritte unten aus, bevor Sie die neuen Anzeigen in der -Version verwenden.

### Erlebnisse beim Targeting mit Entscheidungsbäumen {#save-targeted}

1. Wenn Sie mit den generierten Konzepten zufrieden sind, klicken Sie auf **[!UICONTROL Save Standard Ads]** in der Kopfzeile.

1. Im Dialogfeld **[!UICONTROL Save Standard Ads]**:

   * Überprüfen Sie **[!UICONTROL Advertiser]** und **[!UICONTROL Creative Library]**. Sie sind aus dem Quellkontext vorausgefüllt und können nicht bearbeitet werden.

   * Select legt die zu speichernden Konzepte fest und hebt die Auswahl für alle auf, die nicht gespeichert werden sollen.

   * Überprüfen oder ändern Sie für jedes ausgewählte Konzept die **[!UICONTROL Bundle name]**, denen die neuen Kreativen angehängt sind. Namen werden mit dem Namen des Quellpakets, gefolgt von `-recommendations-` und einem Zähler, vorbefüllt. Jedes ausgewählte Konzept wird in seinem benannten Bundle gespeichert.

   * Überprüfen oder ändern Sie die **[!UICONTROL Name]**, **[!UICONTROL Language]** und Clickthrough-URLs jeder Variante.

1. Klicken Sie auf **[!UICONTROL Save Standard Ads]**.

   Die Kreativen und Bundles werden in der Quell-Kreativbibliothek gespeichert und Sie kehren zum ursprünglichen Erlebnis zurück. Bei veröffentlichten Live-Entscheidungen wird das Dialogfeld Bundle-Zuweisung und -Optimierung der Verzweigung geöffnet.

1. Wenn sich das Dialogfeld für die Bundle-Zuweisung und -Optimierung der Verzweigung öffnet:

   1. Aktivieren Sie auf der Registerkarte **[!UICONTROL Assign Bundles]** das Kontrollkästchen neben jedem neu zuzuweisenden Bundle.

   1. (Optional) Überprüfen oder ändern Sie auf der Registerkarte **[!UICONTROL Creative optimisation]** die Einstellungen für die [Rotation und Planung](experience-optimization-scheduling-targeting.md#rotation-settings).

   1. Klicken Sie auf **[!UICONTROL Save]**, um die Änderungen an der Verzweigung zu speichern.

   Wenn das Dialogfeld nicht geöffnet wird, [bearbeiten Sie das Erlebnis](experience-edit-targeting.md), um [die Bundles zuzuweisen](experience-assign-creative-bundles.md) und [Optimierung und Planung konfigurieren](experience-optimization-scheduling-targeting.md). Befolgen Sie die entsprechenden Schritte zum Speichern und Veröffentlichen für den verwendeten Editor.

### Erlebnisse ohne Targeting mit Entscheidungsbäumen {#save-nontargeted}

1. Wenn Sie mit den generierten Konzepten zufrieden sind, klicken Sie auf **[!UICONTROL Save Standard Ads]** in der Kopfzeile.

1. Im Dialogfeld **[!UICONTROL Save Standard Ads]**:

   * Überprüfen Sie **[!UICONTROL Advertiser]** und **[!UICONTROL Creative Library]**. Sie sind aus dem Quellkontext vorausgefüllt und können nicht bearbeitet werden.

   * Select legt die zu speichernden Konzepte fest und hebt die Auswahl für alle auf, die nicht gespeichert werden sollen.

   * Überprüfen oder ändern Sie die **[!UICONTROL Name]**, **[!UICONTROL Language]** und Clickthrough-URLs jeder Variante.

1. Klicken Sie auf **[!UICONTROL Save Standard Ads]**.

   Die neuen Kreativen werden ohne Bundle-Anhänge in der kreativen Quellbibliothek gespeichert und Sie kehren zum ursprünglichen Anzeigen-Tag zurück.

1. [Weisen Sie die neuen Kreativen dem Anzeigen-Tag zu](experience-tag-assign-creatives.md) und überprüfen Sie dann die [Einstellungen für die kreative Optimierung und Planung](experience-optimization-scheduling-no-targeting.md).

>[!MORELIKETHIS]
>
>* [Über Erlebnisse in Advertising Creative](experience-about.md)
>* [Standardanzeigen in Creative Studio verwalten](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [Varianten von flexiblen HTML5-Kreativen generieren](/help/creative/creative-libraries/creative-generate-variations.md)
>* [Zuweisung von Kreativ-Bundles zu einem endgültigen Knoten aufheben](experience-assign-creative-bundles.md)
>* [Kreative einem Anzeigen-Tag für Erlebnisse ohne Targeting zuweisen](experience-tag-assign-creatives.md)
