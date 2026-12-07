# Peppol Logistics

## 1. What is Peppol Logistics?

Peppol started with e-procurement and became best known for e-invoicing. Peppol Logistics uses the same network for logistics documents.

Instead of building a separate EDI or API connection (EDIFACT, custom APIs) with every carrier, warehouse or customer, companies send standard documents to any partner on the network. The standards are called Peppol BIS (Business Interoperability Specifications).

**Who uses it:** shippers, logistics service providers, carriers, warehouses and receivers.

---

## 2. Logistics UBL vs. Invoice UBL

**Same:**

- UBL 2.x XML with `cac:` and `cbc:` elements, ISO dates and code lists.
- Schematron business rules on top of the XML schema.
- Same Peppol network (eDelivery, AS4 transport).

**Different:**

| Area | Peppol Invoice (Billing 3.0) | Peppol Logistics |
| --- | --- | --- |
| UBL types | `Invoice`, `CreditNote` | `DespatchAdvice`, `ReceiptAdvice`, `Waybill`, `TransportExecutionPlan`, `TransportationStatus`, `WeightStatement` |
| Focus | Money, tax, payment | Goods, packaging, parties, route, status |
| Typical elements | `TaxTotal`, `PaymentMeans`, `LegalMonetaryTotal`, `Price` | `Shipment`, `Consignment`, `GoodsItem`, `TransportHandlingUnit`, `ShipmentStage`, `TransportMeans` |
| Prices and VAT | Central | Not part of the despatch advice |
| Specification ID | Billing 3.0 identifiers | `urn:fdc:peppol.eu:logistics:trns:advanced_despatch_advice:1` |
| Profile ID | Billing process ID | `urn:fdc:peppol.eu:logistics:bis:despatch_advice_only:1` or `...:despatch_advice_w_response:1` |

### Example elements

These are indicative. Which element appears depends on the document, so check each document's syntax page.

- **Parties:**
  - **Despatch Advice:** `cac:DespatchSupplierParty` (sender, with ship-from address) and `cac:DeliveryCustomerParty` (consignee, with ship-to address). Buyer, seller, originator customer, carrier and manufacturer can also appear.
  - **Waybill and Transport Execution Plan** typically use `cac:ConsignorParty`, `cac:ConsigneeParty`, `cac:CarrierParty` and `cac:FreightForwarderParty`.
- **Shipment and goods:** `cac:Shipment`, `cac:Consignment`, `cac:GoodsItem`, `cbc:GrossWeightMeasure`, `cbc:NetWeightMeasure`, `cbc:GrossVolumeMeasure`.
- **Packaging:** `cac:TransportHandlingUnit` (pallets, containers, package or SSCC identifiers).
- **Transport:** `cac:ShipmentStage`, `cbc:TransportModeCode`, `cac:TransportMeans`, loading and unloading locations.
- **Dangerous goods and status:** `cac:HazardousGoodsTransit` (UN number, hazard class) and transport events (milestones, timestamps, status codes).

A freight invoice is **not** a Logistics document. It is a normal Peppol Billing invoice.

### Despatch advice: two variants

- **Only:** the sender announces the shipment. No reply is expected.
- **With response or receipt advice:** the receiver replies. The advice can be sent before the goods leave, so errors can be fixed before transport. The consignee then confirms or rejects it with a Receipt Advice.

### Examples of business rules

- Every line needs the seller's item ID or a standard item ID.
- Every despatch advice needs an item name.
- Delivered quantity cannot be negative.
- Despatch, delivery customer and carrier parties need a name or an identifier.

---

## 3. What about eFTI?

Peppol Logistics and eFTI are separate and not legally linked.

| Area | Peppol Logistics | eFTI |
| --- | --- | --- |
| Purpose | Exchange business documents | Share regulatory freight data with authorities |
| Direction | B2B | B2A |
| Data model | UBL documents (BIS) | eFTI common data set |
| Obligation | Voluntary for businesses | Voluntary for businesses |
| 2027 date | Not relevant | From 9 July 2027 authorities must accept eFTI data from certified platforms |

- Both build on the EU eDelivery approach.
- A Peppol message is **not** automatically an eFTI submission. The platform must be certified as an eFTI platform.
- Moving data from one to the other (for example Despatch Advice to eFTI) needs a mapping between the data models.
- Finnish Peppol stakeholders have described the aim as the two complementing each other.
- In Germany, businesses are not required to use eFTI. A review in 2029 will assess whether it should become mandatory.

---

**Sources:**

- [Peppol Waybill business rules (T125)](https://docs.peppol.eu/logistics/rules/T125/)
- [UBL 2.3 specification](https://docs.oasis-open.org/ubl/UBL-2.3.html)
- [Peppol Waybill 1.1 syntax](https://docs.peppol.eu/logistics/syntax/Waybill/)
- [OpenPeppol logistics specifications](https://docs.peppol.eu/poacc/upgrade-3/)
- [Basic rules for Peppol Waybill](https://docs.peppol.eu/logistics/rules/T125-basic/)
