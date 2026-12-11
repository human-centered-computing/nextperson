[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextPerson

## Zweck

**NextPerson ist das eigenständige NextLife-Modul, in dem alle Informationen über eine Person zusammengeführt werden.** Es ist die zentrale, personenzentrierte Informations- und Zugangsstelle für autorisierte Institutionen, Dienste und Module, nicht nur ein Basisprofil oder Verzeichnis.

## Informationsumfang (Entwurf)

- Alle über autorisierte Quellen zugänglichen personenbezogenen Informationen: Basisprofil und Beziehungen, institutionelle Mitgliedschaften, Bildung, Beschäftigung, Aufgaben, Projekte, Beiträge, Dokumente, Rückmeldungen, Diensthistorie und weitere relevante Fachdaten. Die Liste ist erweiterbar; keine Kategorie wird standardmäßig erhoben oder offengelegt.
- Nach Authentifizierung durch NextID und entsprechender Autorisierung kann die Person ihre verfügbaren eigenen Informationen an einer Stelle einsehen. Delegierter oder institutioneller Zugriff bleibt auf den genehmigten Zweck und die genehmigten Felder beschränkt.
- NextPerson führt verteilte Datensätze anhand verifizierter Personenreferenzen zusammen. Falls zeitgesteuerte Erhebung oder Speicherung erforderlich ist, werden genehmigte Quellschnittstellen (gegebenenfalls NextIntegration/NextCollect) genutzt. Quellenverantwortung, Herkunft, Aktualität und Berichtigungswege bleiben erhalten. Nur begründete Informationen werden gespeichert; Anmeldedaten verbleiben in NextID, maßgebliche Fachdaten in den Quellsystemen.
- Beide NextID-Betriebsmodelle werden unterstützt: gemeinsam für mehrere Institutionen oder institutionseigen. Verifizierte, aussteller- und mandantenbezogene Kennungen und Zuordnungen statt vermuteter globaler Kennungen oder Namens-/E-Mail-Übereinstimmungen; keine unbefugte institutionsübergreifende Offenlegung.

## Verantwortlichkeiten

| Modul | Verantwortung |
| --- | --- |
| NextID | Eine eindeutige, beständige Personenidentität etablieren und authentifizieren. |
| NextRole | Rollen, Berechtigungen und Zugriffsrichtlinien zu dieser Identität definieren und auswerten. |
| NextPerson | Berechtigte Anfragen zu Personeninformationen bearbeiten, Daten aus angebundenen Systemen abrufen und zusammenführen. |

NextPerson ist der logische Abfragepunkt für Personeninformationen und ersetzt weder die führenden institutionellen Datensysteme noch den Identitätsanbieter.

## Zugriffsablauf

1. NextID authentifiziert die anfragende Person und stellt ihre eindeutige Identität fest.
2. NextRole ermittelt die zulässigen Daten und Aktionen, einschließlich Eigenzugriff, institutionellem und delegiertem Zugriff.
3. NextPerson ordnet die gesuchte Person den zulässigen Kennungen der Quellsysteme zu.
4. Adapter rufen Informationen über Dienste, APIs oder andere genehmigte Integrationsverfahren ab.
5. NextPerson liefert eine einheitliche Ansicht mit Quelle, Zeitstempel, Prüfstatus sowie Hinweisen auf fehlende oder widersprüchliche Daten.

## Prinzipien

- Eine logische Gesamtansicht erfordert keine zentrale Speicherung aller Daten. Föderierter bedarfsgerechter Zugriff hat Vorrang; Zwischenspeicherung erfolgt nur begründet, zulässig und geschützt.
- Berechtigungen gelten pro Person, Institution, Datenkategorie und Aktion; eine Anmeldung allein gewährt keinen umfassenden Zugriff.
- Datenminimierung, Zweckbindung, Aufbewahrungsregeln, geltendes Recht und Rechte der Betroffenen sind zu berücksichtigen. Keine echten personenbezogenen Daten oder Zugangsdaten im Repository.
- Herkunft, Korrekturwege, transparente Zugriffshistorie und überprüfbare Integration werden vorgesehen.
- Neue institutionelle Adapter sollen ohne Änderung des zentralen Identitätsmodells ergänzt werden können.

## Status

Architektur- und Umfangsdefinition; produktive Schnittstellen, Adapter und Datenspeicher sind noch nicht implementiert.
