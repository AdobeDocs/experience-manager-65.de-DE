---
title: Status der Funktionen der Touch-optimierten Benutzeroberfläche
description: Spezifische Versionshinweise für [!DNL Adobe Experience Manager] Touch-optimierte Benutzeroberfläche.
exl-id: 7b71e8db-e8c6-4470-bc22-db3d4600b7fc
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 0ebbe05729efef4b6dab6b77f7176ca7566a352d
workflow-type: tm+mt
source-wordcount: '1144'
ht-degree: 77%
---
# Status der Funktionen der Touch-optimierten Benutzeroberfläche {#touch-ui-feature-status}

Ab Adobe Experience Manager (AEM) 6.4 aufwärts: [Die klassische Benutzeroberfläche ist veraltet](../release-notes/deprecated-removed-features.md). Adobe führt keine weiteren Verbesserungen an der klassischen Benutzeroberfläche durch und Anwender werden ermutigt, die neuen Funktionen der Touch-optimierten Benutzeroberfläche zu verwenden.

Mit der Version 6.0 führte AEM eine neue Benutzeroberfläche ein, die als „Touch-optimierte Benutzeroberfläche“ (Touch-Benutzeroberfläche) bezeichnet wird und an die [!DNL Adobe Experience Cloud] und die allgemeinen Richtlinien für Benutzeroberflächen von Adobe angepasst ist. Da sich die Funktionalitäten der beiden Benutzeroberflächen inzwischen nahezu entsprechen, ist diese Benutzeroberfläche nun die Standardbenutzeroberfläche von AEM. Die alte, Desktop-orientierte Benutzeroberfläche wird hingegen als „klassische Benutzeroberfläche“ bezeichnet.

Die meisten Funktionen sind zwar in der Touch-optimierten Benutzeroberfläche vorhanden, allerdings ist die Entwicklung einiger Funktionen noch nicht abgeschlossen. Diese werden dann in künftigen Versionen hinzugefügt.

In der folgenden Liste ist der Status der in AEM 6.5 verfügbaren Funktionen aufgeführt.

Empfehlungen für Kunden, die ein Upgrade auf AEM 6.5 durchführen, finden Sie unter [Benutzeroberflächenempfehlungen für Kunden](/help/sites-deploying/ui-recommendations.md).

>[!NOTE]
>
>Diese Seite behandelt nur die Funktionsgleichheit mit der klassischen Benutzeroberfläche. Zusätzliche spezifische Funktionen der Touch-optimierten Benutzeroberfläche, die nicht in der klassischen Benutzeroberfläche verfügbar sind, werden hier nicht aufgeführt.

>[!NOTE]
>
>Diese Liste soll vollständig sein, ist aber nicht vollständig.

## Legende {#legend}

* **Umfassend**: Die Funktion ist nahezu umfassend in der Touch-optimierten Benutzeroberfläche verfügbar.
* **Nahezu umfassend**: Die Funktion ist nahezu umfassend in der Touch-optimierten Benutzeroberfläche verfügbar.
* **Fehlt**: Die Funktion ist in der Touch-optimierten Benutzeroberfläche nicht vorhanden. Für diese Aktion muss die klassische Benutzeroberfläche verwendet werden.
* **Ersetzt**: Die Funktion wurde durch eine neue Implementierung ersetzt, die anders funktioniert.
* **Entfernt**: Die Funktion ist in der Touch-optimierten Benutzeroberfläche nicht mehr vorhanden und wurde nicht ersetzt.

## Funktionsstatus: Sites-Admin {#feature-status-sites-admin}

Diese Liste ist eine Zusammenfassung der Sites Admin-Funktionen der klassischen Benutzeroberfläche (`/siteadmin`) und des Status in der Touch-optimierten Benutzeroberfläche (`/sites.html`).

| Funktion | Status | Kommentar |
|--- |--- |--- |
| Site-Hierarchie navigieren | Umfassend | Mit AEM 6.4 wurde eine [Inhalts-Baumstrukturbaumansicht](/help/sites-authoring/basic-handling.md#content-tree) eingeführt. |
| Workflow starten | Umfassend |  |
| Neue Seite erstellen | Umfassend |  |
| Neue Site erstellen | Umfassend |  |
| Neuen Launch erstellen | Umfassend |  |
| Neue Live Copy erstellen | Umfassend |  |
| Ordner erstellen | Umfassend |  |
| Veröffentlichungsstatus anzeigen | Umfassend | Ab AEM 6.5 wird der Workflow-Status in der Listenansicht angezeigt. |
| Suchen | Umfassend |  |
| Seite kopieren/einfügen (Duplikat) | Umfassend |  |
| Verschieben von Seiten | Umfassend |  |
| Seiten veröffentlichen | Umfassend |  |
| Seiten ohne Replikationsrechte veröffentlichen | Umfassend |  |
| Später veröffentlichen | Umfassend |  |
| Struktur veröffentlichen | Umfassend |  |
| Veröffentlichung von Seiten aufheben | Umfassend |  |
| Veröffentlichung von Seiten ohne Replikationsrechte aufheben | Umfassend |  |
| Veröffentlichung später rückgängig machen | Umfassend |  |
| Löschen | Umfassend |  |
| Sperren/Entsperren | Umfassend |  |
| Eigenschaften anzeigen/bearbeiten | Umfassend |  |
| Berechtigungen für Seiten festlegen | Umfassend |  |
| Versionsverlauf | Umfassend |  |
| Version wiederherstellen | Umfassend |  |
| Struktur wiederherstellen und gelöschte Seiten wiederherstellen | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. |
| Unterschied zwischen vorheriger und aktueller Version anzeigen | Umfassend |  |
| Live Copy-Aktionen (Rollout) | Umfassend |  |
| Siehe „Sprachkopien“ | Umfassend |  |
| Suchen und Ersetzen | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. |
| Benachrichtigungs-Posteingang (JCR-Ereignisse) | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. Wird in Zukunft durch eine andere Implementierung ersetzt. |
| Verweise | Umfassend | Anzeige eingehender Seitenlinks, die zu AEM 6.5 hinzugefügt wurden Aus Leistungsgründen werden nur direkte Links zur Seite angezeigt. |

## Funktionsstatus: Seiten-Editor {#feature-status-page-editor}

Diese Liste ist eine Zusammenfassung der Seiten-Editor-Funktionen der klassischen Benutzeroberfläche (`/cf#`) und des Status in der Touch-optimierten Benutzeroberfläche (`/editor.html`).

| Funktion | Status | Kommentar |
|--- |--- |--- |
| Web-Seiten bearbeiten | Umfassend |  |
| Mobile Webseiten bearbeiten | Umfassend |  |
| Per Design-Import-Tool importierte Inhalte bearbeiten | Umfassend |  |
| E-Mails bearbeiten | Umfassend |  |
| Hybride Mobile-Apps bearbeiten | Umfassend |  |
| Formulare bearbeiten | Umfassend |  |
| Angebote bearbeiten | Umfassend |  |
| Workflow-Modelle bearbeiten | Umfassend |  |
| Modus: Bearbeiten und Vorschau | Umfassend |  |
| Responsive Vorschau | Umfassend |  |
| Modus: Design bearbeiten | Umfassend |  |
| Modus: Strukturvorlage | Umfassend |  |
| Modus: Live Copy-Status | Umfassend |  |
| Anmerkungen hinzufügen | Umfassend |  |
| Bearbeiten von Eigenschaften | Umfassend |  |
| Seiten-Rollout | Umfassend |  |
| Workflow starten und anzeigen | Umfassend |  |
| Workflow-Paket-Handling | Nahezu umfassend | Verfügbar über die Touch-optimierte Benutzeroberfläche. In der klassischen Benutzeroberfläche werden weiterhin mehrere Workflow-Payloads angezeigt. |
| Seite sperren/entsperren | Umfassend |  |
| Seite veröffentlichen | Umfassend |  |
| Veröffentlichen einer Seite aufheben | Umfassend |  |
| Kopieren einer Seite | Entfernt | Verwenden Sie Sites Admin, um [Seiten zu kopieren](/help/sites-authoring/managing-pages.md#copying-and-pasting-a-page). |
| Seite verschieben | Entfernt | Verwenden Sie Sites Admin, um [Seiten zu verschieben](/help/sites-authoring/managing-pages.md#moving-or-renaming-a-page). |
| Seite löschen | Entfernt | Verwenden Sie Sites Admin, um [Seiten zu löschen](/help/sites-authoring/managing-pages.md#deleting-a-page). |
| Verweise einblenden | Entfernt | Verwenden Sie Sites Admin, um die [detaillierte Verweisliste](/help/sites-authoring/author-environment-tools.md#references) anzuzeigen. |
| Auditprotokoll | Entfernt | Verwenden Sie Sites Admin und [öffnen Sie die Aktivitätsschiene](/help/sites-authoring/author-environment-tools.md#events-timeline). |
| Version erstellen | Entfernt | Verwenden Sie Sites Admin, um [neue Versionen zu erstellen](/help/sites-authoring/working-with-page-versions.md#creating-a-new-version). |
| Version wiederherstellen | Entfernt | Verwenden Sie Sites Admin, um [Versionen wiederherzustellen](/help/sites-authoring/working-with-page-versions.md#reverting-to-a-page-version). |
| Launches wechseln | Entfernt | Verwenden Sie Sites Admin, um [zwischen Launches zu wechseln](/help/sites-authoring/launches-promoting.md). |
| Seite übersetzen | Entfernt | Verwenden Sie Sites Admin, um [Seiten zu Übersetzungsprojekten hinzufügen](/help/sites-administering/tc-manage.md). |
| Timewarp (Datum/Uhrzeit auswählen und die Website so, wie sie damals aussah, durchsuchen) | Umfassend |  |
| Berechtigungen festlegen | Umfassend |  |
| ClientContext-Benutzeroberfläche | Ersetzt | Verwenden Sie künftig die [ContextHub](/help/sites-authoring/ch-previewing.md)-Benutzeroberfläche. |
| Inhaltssuche für die unterschiedlichen Medientypen | Umfassend |  |
| Komponentenliste | Umfassend |  |
| Komponenten kopieren und einfügen | Umfassend |  |
| Liste der Komponenten in der Zwischenablage | Fehlt |  |
| Rückgängig/Wiederholen | Umfassend |  |
| Inhalte per Drag-and-Drop in den Komponentenplatzhalter einfügen | Umfassend |  |
| Inhalte mit der automatischen Komponentenerstellung direkt per Drag-and in den ParSys-Platzhalter einfügen | Umfassend |  |

## Funktionsstatus: Text-, Tabellen- und Bildeditor {#feature-status-text-table-and-image-editors}

Diese Liste ist eine Zusammenfassung der Funktionen der Text-, Tabellen- und Bild-Editoren der klassischen Benutzeroberfläche sowie des Status in der Touch-optimierten Benutzeroberfläche.

| Funktion | Status | Kommentar |
| --- | --- | --- |
| Rich-Text-Editor | Umfassend | Verwendbar im Kontext, im Dialogfeld und im Vollbildmodus. |
| RTE-Plug-ins aktivieren/deaktivieren | Umfassend | Kann mithilfe des [Vorlageneditors](/help/sites-authoring/templates.md) erledigt werden. |
| RTE für Nur-Text verwenden | Umfassend |  |
| RTE-Plug-in: Links und Anker | Umfassend |  |
| RTE-Plug-in: Zeichenzuordnung | Umfassend |  |
| RTE-Plug-in: Kopieren/Einfügen | Umfassend |  |
| RTE-Plug-in: Aus Microsoft® Word einfügen | Umfassend |  |
| RTE-Plug-in: Suchen und Ersetzen | Umfassend |  |
| RTE-Plug-in: Textformate (fett, ...) | Umfassend |  |
| RTE-Plug-in: Tiefgestellt und hochgestellt | Umfassend |  |
| RTE-Plug-in: Blocksatz | Umfassend |  |
| RTE-Plug-in: Listen (Aufzählungszeichen/Zahlen) | Umfassend |  |
| RTE-Plug-in: Absatzformat | Umfassend |  |
| RTE-Plug-in: Textstile | Umfassend |  |
| RTE-Plug-in: Quell-Editor (HTML bearbeiten) | Umfassend | Nur im Dialogfeld und im Vollbildmodus verfügbar. |
| RTE-Plug-in: Rechtschreibprüfung | Umfassend |  |
| RTE-Plug-in: Tabelle (eingebetteter Tabellen-Editor) | Umfassend |  |
| RTE-Plug-in: Rückgängig/Wiederherstellen | Umfassend |  |
| RTE-Plug-in: Inline-Bilder zulassen | Umfassend |  |
| Tabelleneditor | Umfassend | Verwendbar im Kontext, im Dialogfeld und im Vollbildmodus. |
| Bild in Tabellenzelle ziehen | Umfassend | In-line-Funktion |
| Bildeditor | Umfassend | Verwendbar im Kontext, im Dialogfeld und im Vollbildmodus. |
| IPE-Plug-ins aktivieren/deaktivieren | Umfassend | Mit AEM 6.3 wurde eine Benutzeroberfläche im [Vorlagen-Editor](/help/sites-authoring/templates.md) eingeführt. |
| IPE-Plug-in: Zuschneiden | Umfassend |  |
| IPE-Plug-in: Spiegeln | Umfassend |  |
| IPE-Plug-in: Rückgängig/Wiederherstellen | Umfassend |  |
| IPE-Plug-in: Imagemap | Umfassend |  |
| IPE-Plug-in: Drehen | Umfassend |  |
| IPE-Plug-in: Zoomen | Umfassend |  |

## Funktionsstatus: Werkzeuge {#feature-status-tools}

Diese Liste ist eine Zusammenfassung verschiedener Tools, die die klassische Benutzeroberfläche umfasst, sowie des Status in der Touch-optimierten Benutzeroberfläche.

| Funktion | Status | Kommentar |
|--- |--- |--- |
| Aufgabenverwaltung | Ersetzt | In 6.0 wurden Projekte und Aufgaben eingeführt. |
| Posteingangs-Workflow | Umfassend |  |
| Konfiguration der Workflow-zu-Seite-Vorlage (`/etc/workflow/wcm/templates.html`) | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. |
| Tagging der Admin-Benutzeroberfläche | Umfassend |  |
| MSM/Blueprint-Steuerungszentrale | Umfassend |  |
| Blueprint-Manager-Benutzeroberfläche | Umfassend |  |
| Benutzeroberfläche für Rollout-Konfiguration | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. |
| Benutzeroberfläche für Benutzende, Gruppen und Berechtigungen | Nahezu umfassend | Verwenden Sie die klassische Benutzeroberfläche für die erweiterte Bearbeitung von Berechtigungen. |
| Versionen bereinigen (`/etc/versioning/purge.html`) | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. |
| Prüfer für externe Links (`/etc/linkchecker.html`) | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. |
| Bulk Editor (`/etc/importers/bulkeditor.html`) | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. |
| Hochladen von Miniaturansichten zum Hinzufügen oder Überschreiben dieser Miniaturansichten | Fehlt | Verwenden Sie die klassische Benutzeroberfläche. |
