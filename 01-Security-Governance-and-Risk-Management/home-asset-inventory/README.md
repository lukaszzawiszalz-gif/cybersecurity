# Home Asset Inventory & Sensitivity Classification

## Project Overview
This project focuses on building an asset inventory for a home-office network and classifying connected devices based on their sensitivity and potential business impact. Using a structured spreadsheet model, each device is evaluated by network access frequency, ownership, physical location relative to the router, operational notes, and data sensitivity levels (*Restricted*, *Confidential*, *Internal-only*, *Public*).

---

## Asset Classification Summary
* **Restricted (Need-to-know):** Devices storing sensitive personal/business data or mobile access points (`Desktop`, `iPad`, `iPhone`), requiring strong access controls and device protection.
* **Confidential (Limited to specific users):** Core infrastructure and output devices (`Network router`, `Printer`) where misconfiguration, unauthorized access, or unattended printouts (including PII such as PESEL numbers) pose notable risks.
* **Internal-only (Users on-premises):** Devices with limited or guest network access (`Guest smartphone`) whose connection to the local network still requires segmentation and oversight.

---

## Repository Files
* `completed-home-asset-inventory.xlsx` – Completed and refined asset inventory spreadsheet with sensitivity classifications and notes.
* `activity-template-home-asset-inventory.xlsx` – Original blank asset inventory template.
* `activity-instructions.docx` – Official task instructions and scenario overview.

---

## Core Competencies Demonstrated
* **Asset Management:** Cataloging network-connected devices and tracking attributes relevant to security and risk exposure.
* **Data & Asset Classification:** Assigning sensitivity tiers based on potential confidentiality, integrity, and availability impacts.
* **Home-Office & Network Risk Awareness:** Identifying security considerations across personal, mobile, and networked hardware in a small-business/remote context.

---

## General Takeaways
Effective security starts with knowing what is connected to the network and what data those devices touch or expose. Even everyday home and office hardware—such as mobile devices or network printers—can introduce meaningful confidentiality or availability risks if left unclassified or poorly managed.

---
*Note: This exercise was completed as part of the **Google Cybersecurity Professional Certificate** program.*
