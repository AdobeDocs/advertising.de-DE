---
title: Verwenden von [!DNL Marketing Channels] mit Adobe Advertising-Daten
description: Erfahren Sie, wie Sie Adobe Advertising-Daten in [!DNL Analytics Marketing Channels] verwenden.
feature: Integration with Adobe Analytics
exl-id: 522c7f01-1138-477d-8018-36030caab55e
TQID: 'https://experienceleague.adobe.com/VQMlRz2xtbbr6Nns5EZOh9zUUKIifKy-DGN-9JateJs'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: f2860a4b-f905-4545-bead-1bbc92564592
    internal-label: Advertising integrations
subfeature_v2:
  - id: cfd751d4-ee56-4323-8fd1-dc174b031709
    internal-label: Analytics integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 6d95caf72d11c404d866e8d091e1ffa89814ae73
workflow-type: tm+mt
source-wordcount: '728'
ht-degree: 0%
---
# Verwenden von [!DNL Analytics Marketing Channels] mit Adobe Advertising-Daten

*Nur Werbetreibende mit einer Adobe Advertising-Adobe Analytics-Integration*

Durch die Verwendung von sowohl Adobe Advertising als auch [!DNL Analytics Marketing Channels] Berichten können Sie wertvolle insight dazu gewinnen, wie Ihre digitalen Medien die Site-Aktivität beeinflussen.

<!-- from video: By using Marketing Channels with your Adobe Advertising data, you can get a more holistic view of how your advertising efforts are affecting site behavior. In particular, you can see the value of your view-through and click-through data, and how your advertising assists or is assisted by other channels. -->

Die folgende Abbildung zeigt, wie Adobe Advertising und [!DNL Marketing Channels] die einzelnen Besuche verfolgen, aus denen die Journey eines Besuchers besteht. Adobe Advertising-Berichte in [!DNL Analytics] sind auf bezahlte Anzeige-, Such-, Social-Media- und Commerce-Kanalwerbung beschränkt, die über Adobe Advertising unter Verwendung der AMO-ID geschaltet wird. [!DNL Marketing Channels] verfolgt jedoch alle Kanäle, die in den [!DNL Marketing Channels] Verarbeitungsregeln konfiguriert sind.

![Wie Adobe Advertising und [!DNL Marketing Channels] die individuellen Besuche auf der Journey eines Besuchers verfolgen](/help/integrations/assets/a4adc-mc-sample-journey2.png)

Beim ersten Besuch ist der Benutzer über eine E-Mail-Kampagne auf die Website gelangt, hat zehn Seitenansichten ausgeführt und ist dann gegangen. Beim zweiten Besuch ist der Benutzer über eine Anzeige auf die Website gekommen, hat zehn Seitenansichten ausgeführt und ist dann gegangen. Beim dritten Besuch trat der Benutzer über die natürliche Suche auf die Website ein, führte fünf Seitenansichten aus, führte eine Konvertierung von 250 $ durch und links. Beachten Sie den Unterschied beim Tracking zwischen [!DNL Marketing Channels] und Adobe Advertising. Der einzige Kanal, den Adobe Advertising auf dieser Journey verfolgt, ist [!UICONTROL Display]. Adobe Advertising verfolgt den [!UICONTROL Display]-Kanalbesuch und ordnet die nachfolgenden Interaktionsdaten (z. B. Seitenansichten) und Konversionen zurück, sodass sie auf den Einfluss dieser Anzeige zurückgreifen. [!DNL Marketing Channels] hingegen bietet eine vollständige Ansicht aller Kanäle.

Da die AMO-ID über den Journey des Besuchers gespeichert bleibt, können Sie anhand der AMO-ID-Daten sehen, wie Adobe Advertising andere Marketing-Kanäle beeinflusst. Die AMO-ID [&#x200B; bleibt standardmäßig 60 Tage lang bestehen](/help/integrations/analytics/overview.md). Sie können die Persistenz jedoch nach Bedarf konfigurieren.

## So kombinieren Sie Daten von Adobe Advertising und Marketing-Kanälen zur Analyse der Medienleistung

Innerhalb von [!DNL Analytics] können Sie die persistenten Paid-Advertising-Daten von Adobe Advertising und die umfassenden Besuchsdaten von [!DNL Marketing Channels] kombinieren, um Ihre Medienleistung besser zu analysieren, damit Sie die Kunden-Journey besser beeinflussen können.

Die folgende Analyse verwendet die Adobe Advertising-Daten, um verschiedene Versionen der Auswirkungen einer Display-Werbung auf die Website-Konversion anzuzeigen. Alle drei Spalten verwenden dieselbe Konversionsmetrik, aber jede Spalte erzählt eine andere Geschichte:

* In Spalte 1 werden die AMO-ID-Daten dargestellt, die auf der gesamten Journey des Besuchers persistent sind. Spalte 1 zeigt an, dass 641 Programmstarts einmal mit einer Adobe Advertising-Anzeige verknüpft wurden, entweder durch ein Viewthrough- oder ein Clickthrough-Ereignis. Diese Ansicht berücksichtigt keine andere [!DNL Marketing Channels]-Attribution.

* Im Datensatz [!DNL Marketing Channels] werden die 641 Anwendungsstarts jedoch anderen Marketing-Kanälen zugeordnet. Die letzten beiden Spalten nehmen die 641 Anwendungsstarts und beschränken die Daten auf die Kanäle [!UICONTROL Display Click-Through] und [!UICONTROL Display View-Through], um die Konversionen anzuzeigen, die in einem Letztkontakt-Attributionsmodell auftreten.

![Beispiel dafür, wie sich eine Display-Anzeige auf die Website-Konversion auswirkt](/help/integrations/assets/a4adc-mc-display-impact.png)

Sie können diese Analyse noch einen Schritt weiterführen. Sie können die Adobe Advertising-Zeile nach Marketing-Kanal weiter aufschlüsseln, um zu sehen, wo die Adobe Advertising-Konversionen den 641-Anwendungen zugeordnet sind, die beginnen. Sie wissen bereits, dass fünf dieser Konversionen einem Last-Touch-Display-Click-Through und 19 einem Last-Touch-Display-View-Through zugeordnet werden. So bleiben 617 Anwendungsstarts, die anderen Marketing-Kanälen zugeordnet werden. Sie können die Dimension Letztkontakt-Kanal per Drag-and-Drop auf den Zeileneintrag Advertising DSP ziehen, um die Kanalzuordnung für die übrigen gestarteten Programme anzuzeigen und die kanalübergreifende Wirkung des Anzeigekanals anzuzeigen.

![Hinzufügen der Dimension „Letztkontakt-Kanal“](/help/integrations/assets/a4adc-mc-display-impact-ltc.png)

Jetzt können Sie sehen, wie die verbleibenden Anwendungsstarts zugeordnet werden. E-Mail wird für 357 Last Touch-Anwendungsstarts angerechnet, für die eine AMO-ID beibehalten wurde. Mit dieser Art von Analyse können Sie die Auswirkungen sehen, die Adobe Advertising Display-Anzeigen auf allen Kanälen hatten. Mit nur einem Datensatz und einem Attributionsmodell wäre dieser insight-Typ nicht verfügbar.

![Beispiel für die kanalübergreifende Auswirkung der Anzeigekanäle](/help/integrations/assets/a4adc-mc-display-impact-x-channel.png)

Sie können die Analyse weiter verbessern, indem Sie ein Stapeldiagramm verwenden, das auf „100 % gestapelt“ eingestellt ist, um Trenddaten im Zeitverlauf anzuzeigen. Diese Visualisierung erleichtert die Überwachung, welche Last-Touch-Marketing-Kanäle durch Ihre Display-Marketing-Kampagnen stärker betroffen sind.

![Beispiel für die kanalübergreifende Trendwirkung der Anzeigekanäle](/help/integrations/assets/a4adc-mc-display-impact-x-channel-trend.png)

>[!MORELIKETHIS]
>
>* [Grundlagen von [!DNL Analytics Marketing Channels]](mc-overview.md)
>* [Verwenden von Adobe Advertising-IDs zum Erstellen [!DNL Marketing Channels] von Verarbeitungsregeln](mc-ids.md)
>* [Warum Kanaldaten zwischen Adobe Advertising und  [!DNL Marketing Channels]](mc-data-variances.md) variieren können
>* [Video: Verwendung von [!DNL Marketing Channels] für Adobe Advertising-Berichte](https://experienceleague.adobe.com/docs/advertising-learn/tutorials/analytics/analytics-reporting-a4adc.html?lang=de)
>* [Überblick über [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)
