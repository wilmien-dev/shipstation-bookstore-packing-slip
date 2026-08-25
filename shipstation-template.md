# Leaf & Spine Books - ShipStation packing-slip template

This code is organised for ShipStation's four packing-slip editor sections. It targets **8.5 x 11 inch full-page Letter output**.

> Important: field replacements must be typed exactly as ShipStation defines them. Test this template inside an eligible ShipStation account before describing it as production-tested.

## 1. Order Header

```html
<style>
  .ls-wrap { color:#26332d; font-family:Arial,Helvetica,sans-serif; font-size:10px; line-height:1.35; }
  .ls-wrap * { box-sizing:border-box; }
  .ls-table { width:100%; border-collapse:collapse; table-layout:fixed; }
  .ls-top td { vertical-align:top; }
  .ls-right { text-align:right; }
  .ls-muted { color:#66756e; font-size:8px; letter-spacing:.04em; }
  .ls-brand { margin-top:18px; }
  .ls-brand td { vertical-align:middle; }
  .ls-brand-name { color:#365f4a; font-family:Georgia,'Times New Roman',serif; font-size:27px; font-weight:bold; }
  .ls-brand-tagline { color:#66756e; font-size:9px; }
  .ls-barcode { text-align:right; }
  .ls-barcode-label { font-size:9px; letter-spacing:.13em; }
  .ls-addresses { margin-top:20px; background:#edf1ed; border-top:1px solid #aeb9b3; border-bottom:1px solid #aeb9b3; }
  .ls-addresses td { width:33.333%; padding:12px 14px; vertical-align:top; border-right:1px solid #d2dad5; }
  .ls-addresses td:last-child { border-right:0; }
  .ls-label { margin-bottom:5px; color:#365f4a; font-size:8px; font-weight:bold; letter-spacing:.18em; text-transform:uppercase; }
  .ls-item-row { page-break-inside:avoid; color:#26332d; font-family:Arial,Helvetica,sans-serif; }
  .ls-item-head { padding:7px 6px; border-bottom:1.5px solid #26332d; font-size:8px; letter-spacing:.10em; text-align:left; text-transform:uppercase; }
  .ls-item-cell { padding:10px 6px; border-bottom:1px solid #dbe1dd; vertical-align:top; font-size:10px; }
  .ls-qty { width:7%; text-align:center; }
  .ls-sku { width:14%; }
  .ls-isbn { width:17%; }
  .ls-description { width:34%; }
  .ls-format { width:12%; }
  .ls-unit,.ls-total { width:8%; text-align:right; }
  .ls-book-title { font-family:Georgia,'Times New Roman',serif; font-size:11px; font-weight:bold; }
  .ls-book-meta { margin-top:3px; color:#66756e; font-size:8px; }
  .ls-summary { width:260px; margin:14px 0 0 auto; border-collapse:collapse; }
  .ls-summary td { padding:4px 5px; }
  .ls-summary td:last-child { text-align:right; }
  .ls-grand td { padding-top:7px; border-top:1px solid #aeb9b3; font-size:12px; font-weight:bold; }
  .ls-shipping { width:100%; margin-top:24px; border-collapse:collapse; }
  .ls-shipping td { padding:8px 10px; background:#365f4a; color:#fff; font-size:8px; letter-spacing:.06em; }
  .ls-shipping td:last-child { text-align:right; }
  .ls-footer { width:100%; margin-top:14px; border-collapse:collapse; table-layout:fixed; }
  .ls-footer td { width:50%; padding-right:18px; vertical-align:top; }
  .ls-footer td:last-child { padding-right:0; padding-left:18px; border-left:1px solid #aeb9b3; }
  .ls-footer h2 { margin:0 0 5px; color:#365f4a; font-family:Georgia,'Times New Roman',serif; font-size:13px; }
  .ls-footer p { margin:0 0 5px; color:#4f5d56; font-size:8px; }
  .ls-legal { margin-top:14px; padding-top:7px; border-top:1px solid #aeb9b3; color:#66756e; font-size:7px; text-align:center; }
</style>

<div class="ls-wrap">
  <table class="ls-table ls-top">
    <tr>
      <td>
        <strong>PACKING SLIP</strong><br>
        <span class="ls-muted">Thank you for supporting an independent bookstore.</span>
      </td>
      <td class="ls-right">
        <strong>Order # [Order #]</strong><br>
        <span class="ls-muted">Order date: [Order Date]</span>
      </td>
    </tr>
  </table>

  <table class="ls-table ls-brand">
    <tr>
      <td>
        <div class="ls-brand-name">leaf &amp; spine</div>
        <div class="ls-brand-tagline">pre-loved books, thoughtfully packed</div>
      </td>
      <td class="ls-barcode">
        <div class="ls-barcode-label">ORDER [Order #]</div>
        <barcode size="small" barcodetype="Code128A" height="3">[Order #]</barcode>
        <div class="ls-muted">Scan to view order</div>
      </td>
    </tr>
  </table>

  <table class="ls-table ls-addresses">
    <tr>
      <td>
        <div class="ls-label">From</div>
        [Warehouse Company]<br>
        [Warehouse Address]
      </td>
      <td>
        <div class="ls-label">Ship to</div>
        [Recipient Address Full Country]
      </td>
      <td>
        <div class="ls-label">Order</div>
        [Total Quantity] item(s)<br>
        [Requested Shipping Service]<br>
        Tracking: [Tracking #]
      </td>
    </tr>
  </table>
</div>
```

## 2. Order Items Header

```html
<tr class="ls-item-row">
  <th class="ls-item-head ls-qty">Qty</th>
  <th class="ls-item-head ls-sku sku">SKU</th>
  <th class="ls-item-head ls-isbn">ISBN</th>
  <th class="ls-item-head ls-description">Description</th>
  <th class="ls-item-head ls-format">Format</th>
  <th class="ls-item-head ls-unit price">Unit</th>
  <th class="ls-item-head ls-total price">Total</th>
</tr>
```

## 3. Order Items

ShipStation repeats this row for every order item.

```html
<tr class="ls-item-row">
  <td class="ls-item-cell ls-qty">[Quantity]</td>
  <td class="ls-item-cell ls-sku sku">[Sku]</td>
  <td class="ls-item-cell ls-isbn">[ASIN]</td>
  <td class="ls-item-cell ls-description">
    <div class="ls-book-title">[Item Title]</div>
    <div class="ls-book-meta">[Product Description]</div>
  </td>
  <td class="ls-item-cell ls-format">[Item Options]</td>
  <td class="ls-item-cell ls-unit price">[Unit Price]</td>
  <td class="ls-item-cell ls-total price">[Extended Price]</td>
</tr>
```

## 4. Order Footer

```html
<div class="ls-wrap">
<table class="ls-summary">
  <tr><td>Items</td><td>[Items Total]</td></tr>
  <tr><td>Shipping</td><td>[Shipping Paid]</td></tr>
  <tr><td>Tax</td><td>[Tax Paid]</td></tr>
  <tr class="ls-grand"><td>Order total</td><td>[Order Total]</td></tr>
</table>

<table class="ls-shipping">
  <tr>
    <td>CARRIER: [Carrier Name]</td>
    <td>[Shipping Service] &nbsp; | &nbsp; TRACKING: [Tracking #]</td>
  </tr>
</table>

<table class="ls-footer">
  <tr>
    <td>
      <h2>Simple returns</h2>
      <p>Contact us within seven days of delivery if your order is incorrect or arrives damaged. Keep the book and packaging while we review your request.</p>
      <p>Replace this demonstration wording with the merchant's approved return policy.</p>
    </td>
    <td>
      <h2>Give this book another chapter</h2>
      <p>Reuse or recycle the packaging, leave a review, and pass the story along when you are finished.</p>
      <p><strong>[Store Website]</strong> &nbsp; | &nbsp; [Store Email]</p>
    </td>
  </tr>
</table>

<div class="ls-legal">[Packing Slip Message]</div>
</div>
```

## Optional store logo

The fictional wordmark keeps the demonstration self-contained. In a client template, replace the wordmark with the store logo field:

```html
<img src="http://images.shipstation.com/[Store Logo]" alt="[Store Name]" style="max-width:260px;max-height:70px;">
```

## Test cases

1. One item with short values.
2. At least five items.
3. A long book title and long product description.
4. A long recipient name and international address.
5. Missing tracking number before label creation.
6. No tax or no shipping paid.
7. Prices disabled in ShipStation Document Options.
8. A multi-page order to check footer placement and repeated headings.
