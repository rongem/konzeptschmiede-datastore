# Beispielmodell Konzeptschmiede

Dieses Repository ist ein **fiktives** Beispiel für ein Modell-Repository der Konzeptschmiede. Alle Organisationseinheiten, Adressen und Inhalte sind erfunden.

Es dient als Testdatenbestand für die Entwicklung und deckt die wichtigsten Modellfunktionen ab:

| Funktion | Wo |
|---|---|
| Platzhalter-Rolle und Bindung | `servicebenutzer` in den Basisdiensten, `bind` in `services/e-akte/service.yaml` |
| abstrakte Rollen aus Service-Templates | `service-owner`, `anwenderbetreuung` |
| globale Rolle | `roles/service-desk` |
| Standard-Ablauf aus dem Template | `service-templates/*/workflows/betriebskonzept-pruefen.yaml` |
| Vorgabetext aus dem Template | `service-templates/*/goals.md` |
| Pflichtangaben des Templates | `required` in `service-templates/fachverfahren/template.yaml` |
| geerbte Service-Level-Klasse | E-Akte (ohne `serviceLevel`, erbt Klasse B) |
| höhere Klasse mit Begründung (Warnung) | Verzeichnisdienst (Klasse A über Windows-Serverplattform mit Klasse B) |
| Terminaufgaben mit Intervall bzw. Termin | `patchday`, `lizenz-verlaengern` |
| Fehlerklassen, Rufbereitschaft, Datensicherung, Überwachung, Anlagen | `services/e-akte/service.yaml` |
| Weiterleitung eines umbenannten Kurznamens | `redirects.yaml` |
| ArchiMate-Verknüpfung | `archimate.yaml`, Feld `archimate` der E-Akte |

Das Format ist in `docs/MODELL.md` des Anwendungs-Repositorys beschrieben.

Die Formatvorlage `templates/vorlage.docx` fehlt noch; ohne sie verwendet Pandoc seine Standardvorlage.
