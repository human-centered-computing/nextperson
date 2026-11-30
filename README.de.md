# NextPerson

[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md)

## Zweck

NextPerson ist ein unabhängiges, menschenzentriertes Modul im NextLife-Ökosystem für den Zugriff auf und die Integration von Personeninformationen aus verschiedenen Institutionen und Diensten.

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
