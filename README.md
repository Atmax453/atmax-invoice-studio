# ATMAX Invoice Studio

Invoice maker for **ATMAX STUDIOS**, a media production agency.

**Open it:** https://atmax453.github.io/atmax-invoice-studio/

## What it does
- Packages you can add, remove, reorder and save for next time
- Automatic subtotal, discount, taxes, payments and balance
- Ghana 2026 taxes preset (VAT 15%, NHIL 2.5%, GETFund 2.5%), all editable, plus any new levy
- Invoice in cedis, dollars, pounds, euros, CFA or any currency you add (rates are typed in, not live)
- Payment tracking with colour-coded status: red unpaid, yellow part paid, green paid in full
- Amount in words, PDF download (A4), WhatsApp-ready text summary
- My invoices list with amounts owed, received and overdue
- Backup and restore to move invoices between devices

## Good to know
- Everything is saved in the browser of the device you use. Nothing is sent to a server.
- After the first visit it works offline. On iPhone, open it in Safari and choose Share > Add to Home Screen to use it like an app.
- Use Settings > Backup & restore to keep a copy of your invoices.

Single-page app: `index.html`, with html2canvas 1.4.1 and jsPDF 2.5.1 in `vendor/`.
