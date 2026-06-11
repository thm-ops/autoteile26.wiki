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