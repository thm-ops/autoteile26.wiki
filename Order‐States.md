# Order States Diagram

## Process overview
<img width="711" height="738" alt="image" src="https://github.com/user-attachments/assets/a32aae36-69c0-46a6-8bcc-538c2da1007c" />


## Definition of order states
### 1. Core States (Standard Flow)
* **`Order Placed`**: The order has been submitted by the customer in the webshop. Payment validation will occur in the next step.
* **`Order Successful`**: The payment has been successfully confirmed. The order is now ready for fulfillment.
* **`In Preparation`**: The order is currently handled by logistics. Items are being picked and packed.
* **`Order Shipped`**: The package has been labeled and physically handed over to the carrier.
* **`In Transit`**: The package is in the carrier's transport network on its way to the customer.
* **`Order Delivered`**: The package has been successfully delivered to the customer (or neighbor/designated drop-off location).

### 2. Exception & End States (Special Cases)
* **`Order Cancelled`**: The order was aborted. This happens either automatically due to a failed payment, or manually by the customer prior to shipping.
* **`Await Return`**: The customer registered a return in the portal or refused delivery. The system is waiting for the physical arrival of the goods.
* **`Returned`**: The returned items have arrived at the warehouse, passed quality check, inventory has been released, and the refund has been issued.
* **`Trigger Refund`**: The payment amount of the selected items will be refunded.
* **`Release Inventory`**: The selected items will be purchasable again in the web-shop.


---

## Allowed State Transitions (Transitions)
To maintain data integrity, state changes are strictly limited to the following paths:

| Source State | Destination State | Trigger / Condition |
| :--- | :--- | :--- |
| `Order Placed` | $\rightarrow$ `Order Successful` | Payment gateway reports `[successful]`. |
| `Order Placed` | $\rightarrow$ `Order Cancelled` | Payment gateway reports `[not successful]`. |
| `Order Successful` | $\rightarrow$ `In Preparation` | System automatically transfers the order to the Warehouse Management System. |
| `In Preparation` | $\rightarrow$ `Order Cancelled` | Customer cancels the order `[yes]`. **System Action:** Triggers `Trigger Refund` and `Release inventory`. |
| `In Preparation` | $\rightarrow$ `Order Shipped` | Logistics completes packing and prints shipping label (`[no]` cancellation). |
| `Order Shipped` | $\rightarrow$ `In Transit` | Carrier scans the package at the initial sorting center. |
| `In Transit` | $\rightarrow$ `Order Delivered` | Carrier reports successful delivery. |
| `Order Delivered` | $\rightarrow$ `Await Return` | Customer requests a return in the portal (`return items = [yes]`). |
| `Await Return` | $\rightarrow$ `Returned` | Logistics confirms receipt of goods (`received items = [yes]`). **System Action:** Triggers `Trigger Refund` and `Release inventory`. |
| `Await Return` | $\rightarrow$ End Node (Archive) | Timeout expires without the goods arriving (`received items = [no]`). |
