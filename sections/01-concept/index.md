---
title: Concept
has_children: false
nav_order: 2
---

# Concept

Here you should explain:
- The type of product developed with that project, for example (non-exhaustive):
    - Application (with GUI, be it mobile, web, or desktop)
    - Command-line application (CLI could be used by humans or scripts)
    - Library
    - Web-service(s)
    - Data processing toolkit (= Library + CLI, or Jupyter Notebook)

- Use case collection
    - Where are the users?
    - When and how frequently do they interact with the system?
    - How do they interact with the system? Which devices are they using?
    - Does the system need to store user's data? Which data? Where?
    - Most likely, there will be multiple roles.
    
## Product and purpose

PackyTrace is a mobile-first web application for consumers of packaged food and beverages. A shopper scanning a milk carton may want to know where the milk came from and which parts of its journey have records. At home, the same person may want to remember which carton they opened or find local recycling instructions.

The concept grew out of a five-month CBI project with a six-person multidisciplinary team. The team developed the original idea and an earlier prototype. This individual project focuses on the consumer experience. Brand dashboards and supplier integrations remain outside the first release.

## Use in everyday life

- **In store.** A shopper uses a phone camera to open a product passport without registering. The shopper can inspect the label, origin and documented stages during a brief visit.
- **At home.** A consumer can choose to save individual packs in My Fridge and return over several days to record opening, consumption or disposal. Two cartons from the same batch can have different household histories.
- **At disposal.** The consumer selects a municipality and looks for instructions for each packaging component. If local data are missing, the application should say so.

## Roles and data

The consumer is the primary user. A visitor can read a passport without saving a personal record. Optional personalization will let consumers prioritize information such as the product journey or expiry reminders. The prototype will use demonstration product and batch records maintained by the developer. Planned SQLite storage will keep household entries and preferences separate from shared batch records. A user’s choice of visible stages must never change the batch’s coverage percentage.
