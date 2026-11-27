# Intelligent Invoice Intake & Exception Review

Independent project using sample data.

## Card

Read supplier PDFs into a local AP register, reconcile totals and dates, and send duplicate or inconsistent invoices to an auditable review queue.

## Overview

Paper Vale receives supplier PDFs and extracts invoice references, payment terms, amounts and line items. It normalizes date and decimal formats, checks whether the lines add up to the subtotal and verifies that subtotal plus tax matches the total. The original invoice stays alongside the extracted fields. Documents with missing information, unreadable scans or duplicate references stay out of the local register until reviewed. A correction requires a named reviewer and a rationale, and the recorded trail preserves the original value. The demonstration uses 30 generated invoices and records USD, EUR and GBP independently.

## Case study

An accounts payable clerk opens two copies of an invoice from the same supplier. One arrived by email and the second came through an internal queue. The invoice reference is the same, but the files look different. A third invoice has a total that exceeds the subtotal and tax. In a manual queue, the clerk has to spot both patterns while typing amounts and due dates into the register.

Paper Vale reads the PDF first. It preserves the source and extracts the supplier, reference, issue date, due date, currency, line items, subtotal, tax and total. The initial version supports three synthetic text-based layouts, including a statement that presents decimal amounts with a comma and dates in day-first order. It compares amounts at cent precision and checks for a repeated invoice under the same supplier. A repeat can also match by file fingerprint. The operator sees the disposition and the reason beside the source.

For this demonstration I generated 30 invoices with labels recorded before extraction. The batch produced 21 validated documents, seven review items and two duplicates. The review items include a due date earlier than issue, a missing due date, mismatched amounts, an unsupported currency and an image-only PDF. In the walkthrough, Fable Steel's GBP 522.96 invoice entered the register. The next source listed a total that differed from subtotal plus tax. A reviewer entered the corrected total, gave the reason and reran the checks. The audit entry kept the original extraction and the amended value.

The AP register separates USD, EUR and GBP. Reconciliation is a document control, and supplier approval, purchase-order matching and payment authorization sit outside the prototype's scope. A production trial would start with known supplier layouts and route image-only documents through tested OCR or manual capture. It could monitor correction frequency, time under review and duplicates found per supplier.

In the workbook's middle scenario, 360 documents each month take 7.5 minutes manually. Routine assisted review takes two minutes, and 18% of documents need eight additional minutes. That leaves about 24.4 hours of capacity per month before considering staffing plans. At $34 per hour, the workbook assigns that time about $828 of gross capacity value and deducts $83 for illustrative operation and maintenance. A finance team would still need to measure actual handling time and check the local exception rate before using the model to budget.

## Technical note

The intake passes the uploaded PDF to PyMuPDF by standard input. A parser maps supplier-specific labels onto a common field structure and normalizes dates and money formats. It checks required fields, supported currencies, date order, line reconciliation and invoice total reconciliation. A content fingerprint and normalized supplier and invoice identifiers identify duplicates. An approval records the operator and rationale, rechecks the edited fields and preserves the first extraction. Image-only and unsupported layouts are routed to review. OCR and two- or three-way purchase-order matching can be evaluated against a larger set of real supplier layouts in a production trial.

## Alternative titles

- Supplier PDF intake with an AP review queue
- From invoice document to reconciled register
- Invoice validation with source-level review

## Professional profile

I built an accounts payable prototype that reads real PDFs, reconciles their amounts and sends exceptions to a reviewer. A run over 30 synthetic invoices registered 21, held two duplicates and surfaced seven items for review. Corrections retain both the source extraction and the reviewer's rationale.

## Video captions

- Fable Steel sends a GBP 522.96 invoice.
- The invoice fields reconcile and enter the AP register.
- The next source total differs from subtotal plus tax.
- Accounts payable records the amended value and its basis.
- A duplicate supplier invoice stays out of the AP register.

## Image descriptions

| Asset | Caption | Alt text |
| --- | --- | --- |
| Cover | The intake desk compares invoices against their source documents. | Paper Vale intake composition with a supplier invoice, an amount check and AP status. |
| Overview | The invoice desk shows validation status and outstanding review work. | Accounts payable register with document counts, review items and duplicate holds. |
| Main interaction | A source PDF reconciles and enters the local register. | Fable Steel invoice AP-027 recorded in GBP for 522.96. |
| Detail | Compare the original PDF directly with extracted fields. | Invoice document inspector showing supplier reference, dates, line amounts and tax. |
| Workflow | The review log connects a changed amount with the reviewer and rationale. | Audit log showing AP-028 reviewed after an amended total. |
| Exception | Invalid totals and repeated documents are held for review. | Exception list with a total mismatch and a potential supplier duplicate. |
| Impact | Balances stay in original currency. | Currency summary with separate USD, EUR and GBP totals. |
