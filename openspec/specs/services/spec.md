# services Specification

## Purpose
Maintains the catalog of billable services (GOÄ positions) that invoices are built from, with the price of each service at the supported multipliers.

## Requirements

### Requirement: Service catalog entry
A service SHALL hold a short name, the original GOÄ number, a description, an optional note, its points, and a list of amounts, each pairing a factor with a price. The supported factors SHALL be `1.0`, `1.8` and `2.3`.

#### Scenario: Service with several factors
- **WHEN** a service is saved with prices for factors `1.0` and `2.3`
- **THEN** both amounts are stored with the service and returned with it

#### Scenario: Unsupported factor
- **WHEN** a service is submitted with a factor other than `1.0`, `1.8` or `2.3`
- **THEN** the request is rejected as invalid

### Requirement: Manage services
The system SHALL let users create services, update them, find one by id, and list them page by page with the total count.

#### Scenario: Finding a service
- **WHEN** a user opens the service with a given id
- **THEN** the full service with all its amounts is returned

### Requirement: Services list
The services page SHALL list services 10 per page with their Kürzel, GOP number, description, points and the price for each factor, SHALL offer "Leistung anlegen", and SHALL open a service when it is selected.

#### Scenario: Listing services
- **WHEN** a user opens the services list
- **THEN** the first 10 services are shown with a column per factor and the total number of services

#### Scenario: Opening a service
- **WHEN** a user selects a service in the list
- **THEN** the service form opens filled with that service

### Requirement: Service form
The service form SHALL record Kürzel, GOP-Nr, Punkte, Beschreibung, an optional Hinweis, and one price field per factor (`1.0`, `1.8`, `2.3`). Kürzel, GOP-Nr and Beschreibung SHALL be required, points SHALL NOT be negative, and each price SHALL be either empty or positive. Prices SHALL accept a comma as decimal separator. Only factors with a price SHALL be stored as amounts.

#### Scenario: Service billed only at two factors
- **WHEN** a user fills in prices for `1.0` and `2.3` and leaves `1.8` empty
- **THEN** the service is stored with amounts for `1.0` and `2.3` only

#### Scenario: Price with a comma
- **WHEN** a user enters `20,11` as price
- **THEN** the price is stored as 20.11

#### Scenario: Missing GOP number
- **WHEN** a user submits the form without a GOP-Nr
- **THEN** the field shows "GOP-Nr ist erforderlich" and nothing is saved

### Requirement: Save a service
Saving a new or edited service SHALL store it, confirm with "Leistung gespeichert", and return to the services list.

#### Scenario: Creating a service
- **WHEN** a user completes the form for a new service and chooses "Anlegen"
- **THEN** the service is stored and the user is back on the services list
