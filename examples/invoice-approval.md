# Example: Invoice approval workflow

## Outcome

Route invoices for review while preserving financial controls. The automation must not independently authorize payment.

## Flow

1. Receive invoice from an approved mailbox or upload portal.
2. Check sender, file type, size, and malware scanning status.
3. Extract supplier, invoice number, date, currency, line items, tax, and total.
4. Validate extracted fields and compare against purchase order/vendor records.
5. Detect duplicate invoice numbers and suspicious mismatches.
6. Apply deterministic policy checks for thresholds and required approvers.
7. Create an approval task with the source document and extracted values.
8. Record approver identity, decision, timestamp, and comments.
9. Only after approval, pass the authorized record to the organization's existing finance process.
10. Reconcile processing status and alert on failures.

## Controls

- AI extraction is advisory; validate critical fields.
- Never let the model approve or initiate payment.
- Require authorized human approval and separation of duties.
- Preserve the original document and an audit trail.
- Escalate mismatched totals, unknown suppliers, duplicates, and policy exceptions.

## Tests

Test poor scans, multiple currencies, tax edge cases, duplicate files, changed bank details, rejected approvals, and partial downstream outages.
