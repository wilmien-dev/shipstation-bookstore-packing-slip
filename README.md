# ShipStation Bookstore Packing Slip

🔗 **Live Demo:**  
https://wilmien-dev.github.io/shipstation-bookstore-packing-slip/

<img width="1200" height="900" alt="shipstation-bookstore-portfolio-cover" src="https://github.com/user-attachments/assets/3af57636-3a05-4dae-b245-6a7803a8e9fe" />

## Purpose

This is a fictionalised portfolio demonstration created to showcase my skills and technical capabilities without disclosing confidential or proprietary information.
The project demonstrates how a customised, branded packing slip can be created using HTML and CSS for ShipStation.
Although the original project brief included a retail packing slip in PDF format as a reference, this demonstration uses a fictional bookstore, 
fictional order data, original wording and a distinct visual identity to maintain confidentiality and respect intellectual property rights.

## Included files

- `index.html` - browser preview containing safe fictional sample data.
- `shipstation-template.md` - copy-ready code divided into ShipStation's four template sections.

## Demonstrated skills

- Translating a PDF document structure into print-safe HTML/CSS.
- Building a US Letter (8.5 x 11 inch) packing slip.
- Using ShipStation field replacements for order, recipient, shipment and item data.
- Respecting ShipStation's repeating Order Items section.
- Adding a ShipStation-generated Code 128 order barcode.
- Designing for long addresses, long descriptions and multi-item orders.
- Separating browser sample data from the production template.

## How to view

Open `index.html` in Chrome or Edge. Use Print Preview with:

- Paper: Letter
- Scale: 100%
- Margins: None
- Background graphics: On
- Headers and footers: Off

## How to install in ShipStation

1. Confirm the account plan supports custom packing-slip templates.
2. Go to Account Settings > Templates > Packing Slips.
3. Copy the default Letter-size template; do not edit a live template.
4. Paste each section from `shipstation-template.md` into the matching editor section.
5. Save the development copy.
6. Preview against test orders before assigning it to a store.

## Important limitations

- The browser preview is visually validated but does not execute ShipStation field replacements or its proprietary `<barcode>` element.
- ShipStation controls hidden parts of the packing-slip table structure, so final spacing must be tested inside a real account.
- Tracking, carrier and service fields may be blank before a label is created.
- `[ASIN]` displays an ASIN or ISBN only when that data is available in ShipStation.
- The return wording is fictional and must be replaced with an approved policy for production.

## Portfolio integrity statement

Describe this as a **ShipStation-ready demonstration** until you have tested it inside ShipStation. After successful account testing, you can accurately describe it as a tested custom ShipStation packing-slip template.

