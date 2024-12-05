# E-Commerce Microservices Plattform
**Team:** Noah, Marc

## Projektübersicht
Dieses Projekt implementiert eine moderne E-Commerce-Plattform basierend auf einer Microservices-Architektur. Das System ist darauf ausgelegt, grundlegende Shopping-Funktionalitäten bereitzustellen und dabei die wichtigsten Microservices-Patterns und Best Practices zu demonstrieren.

## Systemarchitektur

![image](https://github.com/user-attachments/assets/290c6846-0dde-4b3c-8d17-1ed0dcc8a0bf)

_Abbildung 1: Systemarchitektur der E-Commerce Plattform_

### Frontend
- Single Page Application mit React
- Responsive Design für verschiedene Endgeräte
- Kommunikation mit Backend ausschließlich über API Gateway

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
- React.js
- TypeScript
- Tailwind CSS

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
