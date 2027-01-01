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

The system shall identify the available packaging components and their materials.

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

The system shall allow authenticated consumers to configure their dietary preferences, allergens and information priorities.

Acceptance criteria:

- Consumers can select multiple allergens.
- Consumers can specify dietary preferences, including vegan and vegetarian preferences.
- Consumers can modify or remove saved preferences.
- Saved preferences remain available across login sessions.

#### FR-10 — Personalized product information

Related user stories: US-06, US-07.

The system shall adapt the presentation of product information according to consumer preferences.

Acceptance criteria:

- Relevant product information is prioritized.
- Matching declared allergens are highlighted.
- Dietary compatibility is displayed when sufficient product information is available.
- Insufficient information produces an unknown status.
- Personalization preserves the original product and batch records.

#### FR-11 — Household inventory management

Related user story: US-08.

The system shall allow authenticated consumers to maintain a personal food inventory.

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

The system shall display available sustainability information associated with products and packaging.

Acceptance criteria:

- Available environmental characteristics are displayed.
- The source of sustainability information is identified.
- Demonstration data is distinguishable from verified data.
- Missing sustainability information is explicitly indicated.

#### FR-15 — Authentication and account management

Related user stories: US-14, US-15.

The system shall support consumer registration, authentication and logout.

Acceptance criteria:

- Consumers can create an account.
- Registered consumers can log in and log out.
- Invalid credentials prevent authentication.
- Guest access remains available for public passports.
- Personal inventories and preferences are accessible only to their respective account owners.

#### FR-16 — Personalized onboarding

Related user stories: US-16, US-17, US-18.

The system shall offer optional personalization during the initial authenticated consumer experience.

Acceptance criteria:

- First-time users are offered preference configuration.
- Consumers can save or skip personalization.
- Returning consumers can access their saved preferences.
- Consumers can return to the originally scanned product after authentication and onboarding without rescanning.

#### FR-17 — Earn experience points

The application shall award authenticated consumers experience points (XP) for eligible actions.

Acceptance criteria:

- A new account starts with 0 XP. Guests can still consult public passports and recycling guidance without registering.
- Opening a valid batch passport through simulated scanning or manual lookup earns 5 XP. Both lookup methods share the same reward.
- Opening available local disposal instructions for that batch earns 5 XP. Missing instructions earn no XP.
- Marking an active fridge batch as consumed on or before its recorded expiry date earns 10 XP. A missing expiry date earns no consumption XP. Recording a discarded batch never deducts points.
- Each action earns XP once per account, GTIN and batch number. Refreshing, repeating a request or removing and re-adding the same batch cannot earn the same reward again.
- Failed actions leave the balance and history unchanged. Rewards do not alter shared product or batch information.

#### FR-18 — Grow a virtual tree

The application shall show each consumer's progress as a virtual tree on the Rewards page.

Acceptance criteria:

- The page shows total XP, the current stage and the XP needed for the next stage.
- A seed represents 0–9 XP, a sprout 10–19 XP and a tree 20 XP or more. At the final stage, the page displays the completed milestone.
- Each stage has a text label so that progress remains understandable without colour or illustrations.
- The page explains that the tree represents in-app activity. It makes no claim that a real tree was planted, packaging was recycled or food waste was prevented.

#### FR-19 — Complete a weekly challenge

The application shall offer a weekly challenge that encourages consumers to use more than one product feature.

Acceptance criteria:

- The challenge requires two different eligible action types from FR-17 during the same week. A repeated action type cannot fill both places.
- The Rewards page shows progress from 0/2 to 2/2. Only newly awarded actions count.
- Weeks start on Monday at 00:00 in the Europe/Rome time zone. At the start of a new week, challenge progress resets. Previously earned XP and achievements remain available.
- Completing the challenge unlocks one weekly badge. The badge grants no additional XP.

#### FR-20 — Review achievements and activity

The application shall provide a private record of earned XP and weekly badges.

Acceptance criteria:

- Each reward entry identifies the action, product, batch, date and points earned. Entries appear newest first.
- Each weekly badge identifies its challenge week. Reopening the page cannot duplicate a badge.
- The XP balance equals the sum of the consumer's reward entries and persists after logout and login.
- Guests cannot read reward records. Changing accounts displays only the current consumer's history and achievements.
- A new account sees an empty history and a suggestion to open a product passport.

### Non-functional requirements

#### NFR-01 — Usability

The application shall provide a straightforward consumer experience suitable for everyday product consultation.

Acceptance criteria:

- Consumers can access a product passport without mandatory registration.
- Product identity, allergen information and recycling guidance are accessible within three interactions after opening a valid product passport.
- Navigation remains consistent across consumer-facing pages.

#### NFR-02 — Responsiveness

The application shall support smartphone and desktop web browsers.

Acceptance criteria:

- Core product information remains readable at viewport widths of 360, 768 and 1440 pixels.
- Core consumer pages do not require horizontal scrolling at the specified viewport widths.
- Interactive elements remain accessible on touchscreens.

#### NFR-03 — Performance

The application shall provide timely access to product information under normal prototype operating conditions.

Acceptance criteria:

- At least 95% of product passport requests complete within two seconds across 50 consecutive requests in a documented local test environment.
- Performance measurements are conducted using the same demonstration dataset and environment.

#### NFR-04 — Data consistency

The application shall maintain consistency between product, batch and traceability information.

Acceptance criteria:

- Invalid chronological relationships between production and expiry dates are rejected.
- Traceability coverage remains between 0% and 100% whenever it can be calculated.
- Duplicate journey documentation does not artificially increase coverage.
- Consumer preferences do not modify shared product or batch records.

#### NFR-05 — Privacy and access control

The application shall protect personal preferences and household inventory information.

Acceptance criteria:

- Guest users cannot access private consumer records.
- An authenticated consumer cannot access another consumer's personal inventory or preferences.
- Consumers can remove their stored preferences.
- Public product consultation does not require the disclosure of personal information.

#### NFR-06 — Accessibility

The application shall present product information in a manner accessible to consumers with different visual and interaction needs.

Acceptance criteria:

- Important warnings are communicated through text in addition to colour.
- Core navigation supports keyboard interaction.
- Product information remains readable when browser zoom is increased to 200%.
- Interactive controls have descriptive labels.

#### NFR-07 — Reliability and error handling

The application shall handle invalid inputs and incomplete product information gracefully.

Acceptance criteria:

- Unknown product identifiers produce informative error messages.
- Missing optional information does not prevent access to the remaining product passport.
- Invalid input does not cause unhandled application errors during the defined validation scenarios.

#### NFR-08 — Maintainability and testability

The application shall support independent verification and modification of its business rules.

Acceptance criteria:

- Core domain rules can be tested independently of the graphical interface and persistent database.
- Each implemented domain validation rule has at least one corresponding automated test.
- The automated test suite and configured static analysis checks pass before integration.

#### NFR-09 — Information transparency

The application shall communicate the completeness and limitations of available product information.

Acceptance criteria:

- Unknown values are distinguishable from zero values.
- Demonstration data is clearly identified.
- Traceability coverage is accompanied by an explanation of its meaning.
- Missing allergen information does not produce an assertion of product safety.

### Implementation constraints

PackyTrace is developed as an individual academic software engineering project.

The implementation is constrained by the available development time, individual development resources and the educational objectives of the course.

The prototype shall remain executable without requiring paid third-party services or access to proprietary industrial supply chain systems.

Acceptance criteria:

- The core application can be executed in a local development environment.
- Demonstration product records are available without external commercial API credentials.
- The installation and execution procedures are documented and reproducible.

Specific architectural and technological decisions are discussed and justified in the Design section.

### Glossary

| Term | Definition |
|---|---|
| Digital Product Passport (DPP) | A structured digital record containing product-related information accessible to consumers. |
| GTIN | Global Trade Item Number, an identifier used to distinguish trade items. |
| QR Code | A two-dimensional barcode that can encode a web address for accessing product information. |
| GS1 Digital Link | A standardized approach to representing GS1 identifiers in web addresses. |
| Product | A commercial food or beverage item with a defined identity and characteristics. |
| Batch | A production lot associated with a specific product. |
| Batch number | An identifier distinguishing production lots of a product. |
| Journey event | A documented activity associated with a stage of a product batch's supply chain journey. |
| External traceability | The ability to inspect available information about product origin and supply chain activities. |
| Internal traceability | Within PackyTrace, the tracking of purchased products throughout their household lifecycle. |
| Traceability coverage | The percentage of distinct expected journey stages for which documentation is available. |
| Consumer profile | A collection of personal preferences used to customize the consumer experience. |
| Allergen | A substance capable of triggering an allergic reaction in susceptible individuals. |
| Household inventory | A consumer's personal collection of purchased food and beverage items. |
| My Fridge | The PackyTrace functionality supporting household inventory management. |
| Packaging component | An individual physical element of product packaging, such as a carton, cap or label. |
| Municipality | A local administrative area whose waste collection rules may determine applicable recycling instructions. |
| Personalization | The adaptation of information presentation according to consumer preferences. |