---
title: Aktionen und Funktionen formularorientierter AEM-Workflows in OSGi- und AEM Forms JEE-Workflows
description: Aktionen und Funktionen formularorientierter AEM-Workflows in OSGi- und AEM Forms JEE-Workflows
contentOwner: khsingh
exl-id: 505b8988-b2b3-4222-b3cb-9b3c6259fdd2
solution: Experience Manager, Experience Manager Forms
feature: Adaptive Forms,AEM Forms on OSGi
role: User, Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: e8f6de9b-cf88-4405-8d10-15efa08c230e
    internal-label: Experience Manager Forms
feature_v2:
  - id: 8c4fb903-572c-5473-ad45-8ebb0d5d8134
    internal-label: AEM Forms on OSGi
  - id: e72c079d-d036-46d5-b43d-29b276a174c2
    internal-label: Authoring and publishing content
subfeature_v2:
  - id: a26f372d-6d7c-452b-81df-594dd4365ae1
    internal-label: Adaptive Forms
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 1880cdd6fa659c17e8efb3854b9b9441ff22c2b2
workflow-type: tm+mt
source-wordcount: '959'
ht-degree: 100%
---
# Aktionen und Funktionen formularorientierter AEM-Workflows in OSGi- und AEM Forms JEE-Workflows {#actions-and-capabilities-of-form-centric-aem-workflows-on-osgi-and-aem-forms-jee-workflows}

## AEM-Posteingang und HTML Workspace {#aem-inbox-and-html-workspace}

Sie können den AEM-Posteingang verwenden, um formularzentrierte AEM-Workflows unter OSGi auszuführen und zu überwachen. Mit dem HTML Workspace können Sie hingegen AEM Forms JEE-Workflows ausführen und überwachen. Die folgende Tabelle zeigt wichtige Aktionen, die im AEM-Posteingang für formularzentrierte AEM-Workflows unter OSGi und in HTML Workspace für AEM Forms-JEE-Workflows verfügbar sind.

<table>
 <tbody>
  <tr>
   <td>Aktionen</td>
   <td>AEM-Posteingang</td>
   <td>HTML-Arbeitsbereich</td>
  </tr>
  <tr>
   <td>Starten eines Prozesses, einer Aufgabe oder einer Formularanwendung<br /> </td>
   <td>Unterstützt<br /> </td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Senden von Aufgaben</td>
   <td>Unterstützt<br /> </td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Zuweisen einer Aufgabe zu einer Gruppe</td>
   <td>Unterstützt<br /> </td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Senden an mehrere Routen</td>
   <td>Unterstützt<br /> </td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Verfolgen von Aufgabenverlauf und -zusammenfassung</td>
   <td>Unterstützt<br /> </td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>E-Mail-Benachrichtigungen</td>
   <td>Unterstützt<br /> </td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Neuzuweisen von Aufgaben</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Anhänge auf Feldebene für adaptive Formulare</td>
   <td>Unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Kalenderansicht</td>
   <td>Unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Kommentare auf Aufgabenebene</td>
   <td>Unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Warteschlangen (freigegebene persönliche Warteschlange, Anfordern von Aufgaben aus der Warteschlange)</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Abwesenheitsbenachrichtigung</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
    <tr>
   <td>Anpassen von Benutzeroberflächenelementen</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Zuweisen einer Aufgabe zu mehreren Benutzenden</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
 </tbody>
</table>

## Formularorientierte AEM-Workflows unter OSGi und AEM Forms JEE-Workflows {#form-centric-aem-workflows-on-osgi-and-aem-forms-jee-workflows}

Formularorientierte AEM-Workflows unter OSGi und AEM Forms JEE-Workflows (AEM Forms on JEE Process Management) bieten unterschiedliche Funktionen. Die folgende Tabelle zeigt wichtige Funktionen, die in formularorientierten AEM-Workflows unter OSGi und Workflows von AEM Forms auf JEE verfügbar sind:

<table>
 <tbody>
  <tr>
   <td>Funktionen</td>
   <td>Formularorientierte AEM-Workflows in OSGi<br /> </td>
   <td>AEM Forms JEE-Workflows</td>
  </tr>
  <tr>
   <td>Adaptive Formulare</td>
   <td>Unterstützt</td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Integration mit anderen AEM-Lösungen</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Freihändige Unterschrift</td>
   <td>Unterstützt</td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Benutzerdefinierte E-Mail-Vorlagen</td>
   <td>Unterstützt</td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Definieren der Aufgabenpriorität</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Zeitüberschreitung für eine Aufgabe nach Fälligkeitsdatum</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Schleifen innerhalb des Workflows</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Verantwortlichen dynamisch wählen </td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Verwenden benutzerdefinierter Metadaten</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>e-Signatur (Adobe Sign)</td>
   <td>Unterstützt <sup>[1]</sup></td>
   <td>Unterstützt <sup>[5]</sup></td>
  </tr>
  <tr>
   <td>Verwalten von Aufgaben- und Formularanwendungen</td>
   <td>Unterstützt <sup>[2]</sup><br /> </td>
   <td>Unterstützt <sup>[2]</sup></td>
  </tr>
  <tr>
   <td>Document Services</td>
   <td>Unterstützt <sup>[3]</sup></td>
   <td>Unterstützt <sup>[3]</sup></td>
  </tr>
  <tr>
   <td>Rendern abgeschlossener Aufgaben als adaptive Formulare oder PDF-Dokumente</td>
   <td>Unterstützt</td>
   <td>Unterstützt [4]</td>
  </tr>
  <tr>
   <td>Integration in das Correspondence Management</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
   <tr>
   <td>Gateways, NO WAIT </td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
   <tr>
   <td>Variablen zum Speichern von Daten </td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>ODER-Teilung und UND-Teilung</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Benutzer-Avatar</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Senden einer E-Mail am Ende des Workflows</td>
   <td>Unterstützt <sup>[7]</sup></td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Aufrufen eines Web-Dienstes aus einem Workflow</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Digitale Signatur</td>
   <td>Unterstützt<br /> </td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Schaltfläche „Zurücksetzen“</td>
   <td>Unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Workflow-Phasen</td>
   <td>Unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Schreibgeschützte adaptive Formulare</td>
   <td>Unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Ausblenden der standardmäßigen Schaltfläche „Speichern“</td>
   <td>Unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Präzise Steuerung des Abschnitts mit Workflow-Details</td>
   <td>Unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Abruf-/Planungs-Service</td>
   <td>Vorkonfiguriert verfügbar</td>
   <td>Benutzerdefinierte Implementierung erforderlich</td>
  </tr>
  <tr>
   <td>Mobile App für adaptive Formulare</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Assembler-Dienst</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>PDF Generator-Dienst</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Formularservice</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Ausgabe-Service</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Document Assurance</td>
   <td>Unterstützt</td>
   <td>Unterstützt </td>
  </tr>
  <tr>
   <td>Skript ausführen</td>
   <td>Unterstützt ECMAScript</td>
   <td>Unterstützt Java-Code-Fragmente</td>
  </tr>
  <tr>
   <td>Assembler</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>  
  <tr>
   <td>HTML5-Formulare, interaktive PDF-Formulare, Formularsatz</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Prozessberichterstellung</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Digitale Signatur</td>
   <td>Unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Startpoint-Kategorien</td>
   <td>Nicht unterstützt </td>
   <td>Unterstützt </td>
  </tr>
  <tr>
   <td>Genehmigung mehrerer Aufgaben </td>
   <td>Nicht unterstützt </td>
   <td>Unterstützt </td>
  </tr>
  <tr>
   <td>Speichern eines Entwurfs unter benutzerdefiniertem Namen</td>
   <td>Nicht unterstützt </td>
   <td>Unterstützt </td>
  </tr>
  <tr>
   <td>Starten eines Prozesses mit vorhandenen Prozessdaten<br /> </td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt </td>
  </tr>
  <tr>
   <td>Speichern eines Startpunkts als Entwurf</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Manager-Ansicht</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Vorlagen suchen</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt<br /> </td>
  </tr>
  <tr>
   <td>Integration mit Anwendungen von Drittanbietern</td>
   <td>Nicht unterstützt <sup>[6]</sup></td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Anhänge auf Aufgabenebene für Workflow-Anwendung oder Startpunkt</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>E-Mail-Erinnerung</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Ändern des Titels bei Zeitüberschreitung einer Aufgabe</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>E-Mail bei Delegierung und Anforderung von Aufgaben</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Delegieren zwischen getrennten Gruppen</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>XSLT-Transformation</td>
   <td>Nicht unterstützt</td>
   <td>Unterstützt</td>
  </tr>
  <tr>
   <td>Dynamische Aufgabenpriorität</td>
   <td>Nicht unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
  <tr>
   <td>Dynamischer Titel</td>
   <td>Nicht unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
    <tr>
   <td>Dynamische Beschreibung</td>
   <td>Nicht unterstützt</td>
   <td>Nicht unterstützt</td>
  </tr>
 </tbody>
</table>

1. Sie können formularzentrierte AEM-Workflows unter OSGi zum Signieren bereits ausgefüllter adaptiver Formulare verwenden. Formularorientierte AEM-Workflows in OSGi unterstützen das externe Signieren von Formularen. [Formularinternes Signieren](../../forms/using/working-with-adobe-sign.md#create-in-form-signing-experience) wird nicht unterstützt.

1. Sie benötigen Zugriff auf den AEM-Posteingang, um formularzentrierte Workflows auf AEM Forms OSGi auszuführen und zu überwachen, und auf HTML Workspace, um Workflows auf AEM Forms JEE auszuführen und zu überwachen.
1. Programmeigene AEM Forms Document Services sind sowohl für formularorientierte AEM-Workflows in OSGi als auch für AEM Forms in JEE-Workflows verfügbar. AEM Workflow nutzt native Dokumenten-Services für formularzentrierte AEM-Workflows unter OSGi und für Workflows von AEM Forms auf JEE (Prozessverwaltung).
1. AEM Forms JEE-Workflows können nur ein adaptives Formular rendern. Das Rendern adaptiver Formulare als PDF-Dokument wird nicht unterstützt.
1. AEM Forms JEE-Workflows verfügen nicht über einen separaten Schritt für Adobe Sign. Sie benötigen für AEM Forms JEE-Workflows ein adaptives Formular, in dem Adobe Sign aktiviert ist. Weitere Informationen finden Sie in der [Dokumentation zu Adobe Sign](../../forms/using/working-with-adobe-sign.md#add-and-configure-the-signature-step-component).
1. Mit dem Schritt [Formulardatenmodell-Service aufrufen](../../forms/using/aem-forms-workflow-step-reference.md#p-invoke-form-data-model-service-step-p) können Sie einen Webservice aufrufen und Daten aus einem Drittanbieterprogramm senden oder abrufen.
1. Sie können den Schritt [E-Mail senden](../../forms/using/aem-forms-workflow-step-reference.md#send-email-step) verwenden, um E-Mails zu senden.

## Unterschiede zwischen den Funktionen von AEM Inbox und AEM Forms-App {#differences-between-aem-inbox-and-aem-forms-app-features}

Zwei der bekanntesten Möglichkeiten zum Starten eines formularbasierten Workflows sind der [AEM-Posteingang](../../forms/using/manage-applications-inbox.md) und die Mobile App von AEM Forms. Die Funktionen von AEM Inbox und AEM Forms-App sind jedoch unterschiedlich. Der AEM-Posteingang funktioniert nur mit [Formular-zentrierten Workflows](../../forms/using/aem-forms-workflow.md), während die AEM Forms-App sowohl mit Formular-zentrierten Workflows als auch mit der Prozessverwaltung verwendet werden kann.

Die folgende Tabelle zeigt die Funktionen von AEM-Posteingang und der AEM Forms App:

<table>
 <tbody>
  <tr>
   <td><p><strong>Aktionen</strong></p> </td>
   <td><p><strong>AEM-Posteingang</strong></p> </td>
   <td><p><strong>AEM Forms-App</strong></p> </td>
  </tr>
  <tr>
   <td><p>Starten einer Formularanwendung</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Unterstützt</p> </td>
  </tr>
  <tr>
   <td><p>Senden von Aufgaben</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Unterstützt</p> </td>
  </tr>
  <tr>
   <td><p>Aufgaben delegieren</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Nicht unterstützt</p> </td>
  </tr>
  <tr>
   <td><p>Verfolgen von Aufgabenverlauf und -zusammenfassung</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Nicht unterstützt</p> </td>
  </tr>
  <tr>
   <td><p>Anlagen auf Aufgabenebene hinzufügen</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Unterstützt</p> </td>
  </tr>
  <tr>
   <td><p>Anlagen auf Aufgabenebene anzeigen</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Unterstützt</p> </td>
  </tr>
  <tr>
   <td><p>Anlagen auf Feldebene hinzufügen</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Unterstützt</p> </td>
  </tr>
  <tr>
   <td><p>Kalenderansicht anzeigen</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Nicht unterstützt</p> </td>
  </tr>
  <tr>
   <td><p>Kommentare hinzufügen</p> </td>
   <td><p>Unterstützt</p> </td>
   <td><p>Unterstützt</p> </td>
  </tr>
 </tbody>
</table>
