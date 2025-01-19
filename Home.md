# E-Commerce Microservices Plattform
**Team:** Noah, Marc

## Projektübersicht
Dieses Projekt implementiert eine moderne E-Commerce-Plattform basierend auf einer Microservices-Architektur. Das System ist darauf ausgelegt, grundlegende Shopping-Funktionalitäten bereitzustellen und dabei die wichtigsten Microservices-Patterns und Best Practices zu demonstrieren.

## Systemarchitektur

![image](https://github.com/user-attachments/assets/4846fa28-edc5-4fc9-b1e8-dddb1f85fa1f)

_Abbildung 1: Systemarchitektur der E-Commerce Plattform_

### Frontend
- Application mit Angualar
- Responsive Design für verschiedene Endgeräte
- Kommunikation mit Backend ausschließlich über API Gateway
- Für styling Ionic

### Backend Services

#### API Gateway
- Zentraler Eingangspunkt für alle Client-Anfragen
- Routing zu entsprechenden Microservices
- Implementierung von Circuit Breaker Patterns
- Load Balancing
- Request/Response Transformation

#### Service Discovery (Eureka)
- Automatische Registrierung von Services
- Health Checking
- Load Balancing Unterstützung
- Dynamische Service Discovery

#### Auth Service
- Benutzerauthentifizierung
- JWT Token Generierung und Validierung
- Rollenbasierte Zugriffskontrolle
- Integration mit API Gateway für Authorisierung

#### Core Services

1. **User Service**
   - Benutzerverwaltung
   - Profilmanagement
   - Adressverwaltung

2. **Product Service**
   - Produktkatalog Management
   - Produktsuche
   - Kategorienverwaltung
   - Preisverwaltung

3. **Cart Service**
   - Warenkorb Management
   - Temporäre Datenspeicherung
   - Preisberechnung

4. **Order Service**
   - Bestellungsverarbeitung
   - Bestellstatus Management
   - Bestellhistorie

### Infrastruktur

#### Datenbank
- Zentrale MySQL Datenbank für alle Services
- Separate Schemas pro Service zur logischen Trennung
- Konsistente Datenhaltung über alle Services

#### Message Bus
- Apache Kafka für Event-Driven Architecture
- Asynchrone Kommunikation zwischen Services
- Event Sourcing für wichtige Geschäftsprozesse

## Technologie Stack

### Frontend
- Angular CLI
- TypeScript
- Ionic

### Backend
- Spring Boot
- Spring Cloud
- Spring Data JPA
- Spring Security

### Infrastruktur
- Docker & Docker Compose
- MySQL
- Apache Kafka
- Eureka Server
- Spring Cloud Gateway

## Entwicklungsprozess
- Git für Versionskontrolle
- GitLab für CI/CD
- Wöchentliche Iterationen
- Regelmäßige Code Reviews
- Dokumentation im Wiki

## Timeline
- Sprint 1 (05.12.2024): Projektdefinition & Repository Setup
- Sprint 2 (12.12.2024): Architekturskizze & Wiki
- Finale Abgabe: 16.01.2024

# Projektreflexion

## Teamarbeit und Umsetzung
Die Zusammenarbeit im Team verlief sehr positiv und effizient. Durch regelmässige Absprachen und eine klare Aufgabenverteilung konnten wir den Grossteil der geplanten Funktionalitäten erfolgreich implementieren. Die wöchentlichen Iterationen haben uns dabei geholfen, den Überblick über den Projektfortschritt zu behalten und frühzeitig auf Herausforderungen zu reagieren.

## Erfolge
Die grundlegende Microservices-Architektur wurde erfolgreich aufgesetzt und die meisten Services arbeiten wie geplant zusammen. Besonders positiv hervorzuheben ist die reibungslose Implementierung der Datenbankstruktur. Das Aufsetzen der MySQL-Datenbank mit getrennten Schemas für die verschiedenen Services verlief problemlos und bildete eine solide Grundlage für die Entwicklung.

Die Integration von Eureka für Service Discovery sowie die Implementierung des API Gateways als zentralen Eingangspunkt haben sich als richtige Architekturentscheidungen erwiesen. Auch die Frontend-Entwicklung mit Angular und Ionic verlief planmässig und ermöglichte uns die Entwicklung einer ansprechenden Benutzeroberfläche.

## Herausforderungen und nicht implementierte Features
Gegen Projektende sind wir auf einen hartnäckigen Datenbankfehler gestossen, der beim Hinzufügen von Produkten zum Warenkorb auftrat. Trotz intensiver Fehlersuche konnte dieser Bug leider nicht mehr vor der finalen Abgabe behoben werden.

Einige der ursprünglich geplanten fortgeschrittenen Features mussten wir aus Zeit- und Komplexitätsgründen zurückstellen:

- Die Integration von Apache Kafka für eine Event-Driven Architecture wurde nicht umgesetzt, da die Einarbeitung in die Technologie mehr Zeit erfordert hätte als verfügbar war
- Das Circuit Breaker Pattern wurde aufgrund seiner Komplexität nicht implementiert, da wir uns auf die Kernfunktionalitäten konzentrieren mussten

## Fazit
Insgesamt können wir mit dem erreichten Projektergebnis zufrieden sein. Die grundlegenden Anforderungen an eine E-Commerce-Plattform wurden erfüllt, und die gewählte Microservices-Architektur hat sich als tragfähig erwiesen. Die nicht implementierten Features sowie der verbleibende Datenbankfehler bieten Potenzial für zukünftige Verbesserungen und Erweiterungen des Systems.