# Definition: Order States
## What are Order States?

Order states describe the different stages an order goes through during its lifecycle in an e-commerce system. Each state represents the current status of an order and defines which actions can be performed next.

The goal of order states is to make the order process transparent, traceable, and easy to manage.

--- 

## Context in Autoteile26

In Autoteile26, order states represent the complete order fulfillment process, from placing an order to the successful delivery of the purchased car parts.

The states focus on the business and logistics process of the online shop and are independent of specific payment providers such as PayPal.

--- 

## Autoteile26 Order Lifecycle Diagram 

<img width="324" height="1921" alt="OderLifecycle_Autoteile26" src="https://github.com/user-attachments/assets/12dac118-26e0-4dcc-bb99-eea2b69b71cb" />

---

## Appendix 

A possible future integration with PayPal can be based on the official PayPal Orders API. The API provides a standardized order workflow, including order creation, approval, authorization, capture, and completion. This makes it possible to map Autoteile26 order states to corresponding PayPal payment events while keeping the order management process independent from the payment provider. For implementation details and supported workflows, refer to the official PayPal documentation.
[[ PayPal Orders API Integration Guide | https://developer.paypal.com/api/rest/integration/orders-api/ ]] and [[Get started wit PayPal REST APIs | https://developer.paypal.com/api/rest/ ]]
 
---

# New Suggestion of Order States Diagram

## Process overview
<img width="711" height="738" alt="image" src="https://github.com/user-attachments/assets/a32aae36-69c0-46a6-8bcc-538c2da1007c" />


## Definition of orderstates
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
