# Übersicht
## Zielbild
### Projektzweck
Dieses Projekt bildet das vereinfachte Identity-and-Access-Management-Modell (IAM) eines mittelständischen Unternehmens nach. 
Ziel ist es, das Zusammenspiel aus Linux-Infrastruktur, zentraler Authentifizierung (Keycloak), Automatisierung per API-Skript und IT-Governance (RBAC, JML, Audits, NIS2-Bezug) praktisch umzusetzen und nachweisbar zu dokumentieren.
### Fiktives Unternehmensszenario
Name: Muster GmbH (fiktiver IT-Dienstleister / Mittelständler, ca. 50 Mitarbeitende)

Abteilungen: IT/Administration, Entwicklung, Finanzen, Personal (HR), Vertrieb

Externe: Dienstleister / Praktikanten (zeitlich befristete Accounts mit eingeschränkten Rechten)
### Technische Architektur
1. Infrastruktur: Ubuntu LTS Server (gehärtet, Firewall, SSH-Keys, automatische Backups)
    
2. Plattform: Docker Compose mit Keycloak, Datenbank (PostgreSQL) und Reverse Proxy (HTTPS)
    
3. Identität & Zugriff: Ein dedizierter Unternehmens-Realm (muster-corp), MFA-Pflicht, Gruppen/Rollen nach Abteilungen, Anbindung von 1–2 Test-Applikationen über OpenID Connect (OIDC)
    
4. Automatisierung: Kleine Python- oder Bash-Skripte gegen die Keycloak Admin REST API für JML-Prozesse, Konfigurations-Exports und hash-gesicherte Audit-Logs
    
5. Governance: Schriftliche IAM-Richtlinie, Rollen-Matrix, quartalsweise Rezertifizierung (Access Reviews) und Mapping auf NIS2-Anforderungen
### Abgrenzung
Keine Anbindung an ein echtes HR-System (z. B. SAP/Personio) – der Auslöser für Onboarding/Offboarding wird über Skripte simuliert

Keine komplette Active-Directory-/Entra-ID-Hybrid-Landschaft

Freigaben und Ausnahmen (Vier-Augen-Prinzip) bleiben bewusst manuell dokumentierte Entscheidungen
## Glossar
**IAM (Identity and Access Management)** 
Gesamtheit aller Prozesse, Richtlinien und Technologien, um digitale Identitäten zu verwalten und Zugriffsrechte auf Systeme gezielt zu steuern.

**Keycloak** 
Open-Source-Plattform für Identity and Access Management (SSO, Benutzerverwaltung, Rollen, MFA, Protokollierung).

**Realm**
Isolierter Verwaltungsbereich in Keycloak. Im Lab gibt es den `master`-Realm nur für die Plattform-Administration und einen separaten Unternehmens-Realm für alle normalen User und Apps.

**SSO (Single Sign-On)** 
Einmalige Anmeldung bei einer zentralen Stelle (Keycloak), um ohne erneute Passworteingabe auf mehrere verbundene Anwendungen zuzugreifen.

**OIDC (OpenID Connect)** 
Modernes Standardprotokoll auf Basis von OAuth 2.0, über das Anwendungen die Identität eines Nutzers bei Keycloak abfragen (Login).

**SAML (Security Assertion Markup Language)** 
Älteres, XML-basiertes Standardprotokoll für SSO – im Unternehmensumfeld noch häufig bei älterer Business-Software oder SAP im Einsatz.

**MFA / 2FA (Multi-Faktor- / Zwei-Faktor-Authentifizierung)** 
Absicherung des Logins über einen zweiten Faktor zusätzlich zum Passwort (z. B. TOTP-Code per Authenticator-App).

**RBAC (Role-Based Access Control)** 
Rollenbasierte Zugriffskontrolle. Rechte werden nicht direkt einzelnen Personen gegeben, sondern an Rollen gebunden (z. B. `finanzen_lesend`), die man dann Nutzern zuweist.

**Least Privilege (Prinzip der minimalen Rechtevergabe)** 
Jeder Account erhält nur genau die Rechte, die für die jeweilige Aufgabe zwingend nötig sind – nicht mehr.

**SoD (Segregation of Duties / Funktionstrennung)** 
Verhinderung von Interessenkonflikten und Missbrauch, indem kritische Aufgaben auf mehrere Rollen verteilt werden (z. B. darf dieselbe Person einen Zugriff nicht gleichzeitig beantragen und selbst genehmigen).

**JML (Joiner, Mover, Leaver)** 
Der komplette Lebenszyklus eines Accounts: Eintritt (Rechte anlegen), Abteilungswechsel (alte Rechte entziehen, neue geben) und Austritt (sofortige Sperrung und Session-Abbruch).

**Rezertifizierung (Access Review)** 
Regelmäßige (z. B. quartalsweise) Prüfung aller vergebenen Berechtigungen: Stimmen die eingetragenen Rechte noch mit der aktuellen Tätigkeit der Person überein?

**Audit Trail / Config-Diff**
Lückenlose Protokollierung aller sicherheitsrelevanten Ereignisse (Logins, fehlgeschlagene Versuche, Admin-Änderungen) sowie Vergleichsstände der Konfiguration, um unbemerkte Änderungen nachzuweisen.

**NIS2** 
EU-Richtlinie zur Netz- und Informationssicherheit (in Deutschland über das NIS2-Umsetzungsgesetz geregelt). Fordert unter anderem nachweisbare Zugriffskontrollen, Backups, Protokollierung und Sicherheitsmanagement.
# Infrastruktur
## Ubuntu LTS
## Container
## Keycloak
## Backups
## Monitoring
# Keycloak Core
## Realm-Konzept
## Authentifizierung und MFA
## User, Gruppen, Attribute
## Clients/Protokolle
## Events
# Berechtigungskonzept (RBAC)
## Rollenmodell
## Least Privilege und SoD
## Rollen-Matrix
# Lifecycle (JML)
## Joiner
## Mover
## Leaver
## Automatisierung
# Governance, Policies und Audits
## IAM-Richtlinie
## Rezertifizierung
## Protokollierung
## Mapping NIS2 und ISO 2700
# Automatisierung
## API-Grundlagen Keycloak
## Export- und Hash-Skripte
## Cron und Systemd-Timer
## Grenzen der Automatisierung
# Dokumentation
## Architektur-Zusammenfassung
## Lessons Learned und Probleme
