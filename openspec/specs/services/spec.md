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

#### Scenario: Listing services
- **WHEN** a user opens the services list
- **THEN** services are returned page by page together with the total number of services
