---
title: Requirements
has_children: false
nav_order: 3
---

# Requirements

## User stories

PackyTrace is designed for consumers who want to understand the products they purchase, manage food at home and make informed consumption and disposal decisions.

The following user stories describe the main interactions between consumers and the application.

### Product identification and transparency

- **US-01** — As a consumer, I want to scan a QR code on a product package so that I can access its digital product passport without installing a dedicated application.

- **US-02** — As a consumer, I want to access structured product information so that I can understand what I am purchasing.

- **US-03** — As a health-conscious consumer, I want to inspect ingredients, nutritional values and declared allergens so that I can make informed purchasing decisions.

### External traceability

- **US-04** — As a consumer, I want to explore the journey of a product batch from its origin to distribution so that I can understand where it comes from.

- **US-05** — As a consumer, I want to know how much of a product's journey is documented so that I can distinguish available information from missing information.

### Personalization

- **US-06** — As a consumer, I want to configure my preferences so that the application prioritizes information relevant to my interests.

- **US-07** — As a consumer with dietary preferences, I want relevant ingredients and declared allergens to be highlighted so that I can identify information requiring my attention.

### Internal traceability

- **US-08** — As a household manager, I want to save purchased products in a personal inventory so that I can keep track of the food available at home.

- **US-09** — As a household manager, I want to identify products approaching their recorded expiry dates so that I can plan consumption and reduce food waste.

- **US-10** — As a household manager, I want to mark products as consumed or discarded so that my inventory reflects their current status.

### Sustainability and recycling

- **US-11** — As an environmentally conscious consumer, I want to identify the materials used in product packaging so that I can understand how to dispose of each component.

- **US-12** — As a consumer, I want to receive recycling instructions relevant to my municipality so that I can follow local waste collection rules.

- **US-13** — As an environmentally conscious consumer, I want to access available sustainability information so that I can consider environmental factors when purchasing products.

### Authentication and personalized access

- **US-14** — As a consumer, I want to access a product passport without creating an account so that I can obtain product information immediately.

- **US-15** — As a consumer, I want to register and log in so that I can retain my personal preferences and household inventory across sessions.

- **US-16** — As a registered consumer, I want to configure my dietary preferences and allergens during my first login so that I can receive relevant product information.

- **US-17** — As a registered consumer, I want to skip personalization and configure my preferences later so that I can access product information without unnecessary delays.

- **US-18** — As a registered consumer, I want to return automatically to the product I originally scanned after completing authentication or personalization so that I do not need to scan the product again.

- **US-19** — As a registered consumer, I want to update or delete my personal preferences so that I remain in control of my personal information.

## Requirements analysis

The requirements of PackyTrace are derived from the user stories and the consumer needs identified during the original innovation project.

The requirements analysis focuses on three complementary dimensions of the consumer experience:

- External traceability, which enables consumers to explore product origins, production batches and documented supply chain stages.
- Personalization, which allows consumers to prioritize product information according to their dietary preferences, allergens and sustainability interests.
- Internal traceability, which supports the management of purchased products, expiry dates and household food inventory.

The current project focuses on the business-to-consumer(B2C) perspective. Enterprise management, commercial analytics and integration with industrial supply chain systems are outside the scope of the initial prototype.

Each requirement is assigned a unique identifier and associated with acceptance criteria to support subsequent software validation.

### Functional requirements

The functional requirements describe the capabilities expected from PackyTrace. Each requirement is associated with relevant user stories and acceptance criteria.

#### FR-01 — Product identification

Related user stories: US-01, US-14.

The system shall identify a product through its product identifier and allow consumers to access its digital product passport through a QR-linked web address.

Acceptance criteria:

- A recognized product identifier retrieves the corresponding product.
- An unknown identifier produces an informative message.
- Product identifiers preserve leading zeros.
- Consumers can access public product information without authentication.

#### FR-02 — Product information

Related user story: US-02.

The system shall provide structured information about the identity and characteristics of a product.

Acceptance criteria:

- The product passport displays the product name, brand, category, quantity and GTIN.
- Product names and brands cannot be blank.
- Products with different identifiers can be distinguished.
- Product information remains independent of individual consumer preferences.

#### FR-03 — Ingredients and nutritional information

Related user stories: US-02, US-03.

The system shall provide available ingredient information and nutritional values for food and beverage products.

Acceptance criteria:

- Consumers can inspect the ingredient list.
- Nutritional values include their measurement units and reference quantities.
- Missing nutritional information is explicitly identified.

#### FR-04 — Allergen information

Related user stories: US-03, US-07.

The system shall display declared allergens and highlight those matching the consumer's configured preferences.

Acceptance criteria:

- Declared allergens remain visible to all consumers.
- Matching allergens are highlighted when preferences are available.
- Missing allergen information is explicitly indicated.
- The system does not interpret missing information as a guarantee of product safety.

#### FR-05 — Batch identification and product journey

Related user stories: US-04, US-05.

The system shall distinguish production batches belonging to the same product and provide their available journey
information.

Acceptance criteria:

- Each batch is associated with a product.
- Each batch has a non-blank batch number.
- Different batches of the same product can be distinguished.
- The expiry date cannot precede the production date.
- Missing origin information is explicitly represented.
- Consumers can inspect documented journey stages, including available locations and dates.

#### FR-06 — Traceability coverage

Related user story: US-05.

The system shall calculate the percentage of distinct expected journey stages for which documentation is available.

Acceptance criteria:

- Complete documentation produces 100% coverage.
- Four documented stages out of six produce 66.7% coverage.
- No documented stages produce 0% coverage when expected stages are defined.
- Coverage is unavailable when no expected stages exist.
- Duplicate stages are counted only once.
- Unexpected stages do not increase coverage.
- Consumer preferences do not change the calculated coverage.

Traceability coverage measures documentation completeness. It does not establish product authenticity, safety or environmental performance.

#### FR-07 — Packaging information

Related user story: US-11.

The system shall identify the available packaging
components and their materials.

Acceptance criteria:

- Each documented component displays its material.
- Products can contain multiple packaging components.
- Unknown materials are explicitly identified.

#### FR-08 — Local recycling guidance

Related user story: US-12.

The system shall provide packaging disposal instructions according to the selected municipality.

Acceptance criteria:

- Consumers can select a supported municipality.
- Disposal instructions are associated with individual packaging components.
- Changing the municipality updates the applicable guidance.
- Missing local instructions are explicitly indicated.

#### FR-09 — Consumer preferences

Related user stories: US-06, US-16, US-19.

The system shall allow authenticated consumers to
configure their dietary preferences, allergens and
information priorities.

Acceptance criteria:

- Consumers can select multiple allergens.
- Consumers can specify dietary preferences, including vegan and vegetarian preferences.
- Consumers can modify or remove saved preferences.
- Saved preferences remain available across login sessions.

#### FR-10 — Personalized product information

Related user stories: US-06, US-07.

The system shall adapt the presentation of product
information according to consumer preferences.

Acceptance criteria:

- Relevant product information is prioritized.
- Matching declared allergens are highlighted.
- Dietary compatibility is displayed when sufficient product information is available.
- Insufficient information produces an unknown status.
- Personalization preserves the original product and batch records.

#### FR-11 — Household inventory management

Related user story: US-08.

The system shall allow authenticated consumers to
maintain a personal food inventory.

Acceptance criteria:

- Consumers can add a product batch to their inventory.
- Consumers can specify the quantity held.
- Consumers can view and update inventory quantities.
- Different batches of the same product remain distinguishable.
- Consumers can remove inventory entries.

#### FR-12 — Expiry reminders

Related user story: US-09.

The system shall identify inventory items approaching their recorded expiry dates.

Acceptance criteria:

- Consumers can view the recorded expiry date of each item.
- Items within the configured reminder period are highlighted.
- Items past their recorded expiry date are distinguishable.
- Consumed and discarded items do not generate active reminders.

#### FR-13 — Consumption and disposal tracking

Related user story: US-10.

The system shall allow consumers to record the consumption or disposal of household inventory items.

Acceptance criteria:

- Available items can be marked as consumed or discarded.
- Updated statuses are retained across sessions.
- Consumed and discarded items are excluded from available inventory quantities.

#### FR-14 — Sustainability information

Related user story: US-13.

The system shall display available sustainability
information associated with products and packaging.

Acceptance criteria:

- Available environmental characteristics are displayed.
- The source of sustainability information is identified.
- Demonstration data is distinguishable from verified data.
- Missing sustainability information is explicitly indicated.

#### FR-15 — Authentication and account management

Related user stories: US-14, US-15.

The system shall support consumer registration,
authentication and logout.

Acceptance criteria:

- Consumers can create an account.
- Registered consumers can log in and log out.
- Invalid credentials prevent authentication.
- Guest access remains available for public passports.
- Personal inventories and preferences are accessible only to their respective account owners.

#### FR-16 — Personalized onboarding

Related user stories: US-16, US-17, US-18.

The system shall offer optional personalization during
the initial authenticated consumer experience.

Acceptance criteria:

- First-time users are offered preference configuration.
- Consumers can save or skip personalization.
- Returning consumers can access their saved preferences.
- Consumers can return to the originally scanned product after authentication and onboarding without rescanning.