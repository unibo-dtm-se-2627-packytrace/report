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

- The requirements must explain **what** (not how) the software being produced should do.
    - You should not focus on the particular problems, but exclusively on what you want the application to do.
- Requirements must be clearly identified, and possibly numbered.
- Requirements are divided into:
    - **Functional**: some functionality the software should provide to the user.
    - **Non-functional**: requirements that do not directly concern behavioral aspects, such as consistency, availability, security, efficiency, etc.
    - **Implementation**: constrain the entire phase of system realization, for instance by requiring the use of a specific programming language and/or a specific software dependency.
        - These constraints should be adequately justified by political / economic / administrative reasons (which must be written down)...
        - ...otherwise, implementation choices should emerge *as a consequence of* design (and therefore described in the design section).
- If there are domain-specific terms, these should be explained in a **glossary**.
- Each requirement must have its own **acceptance criteria**.
    - These will be important for the validation phase. 

> You may consider adding a use-case diagram here (via PlantUML) to better visualize the requirements and their relationships