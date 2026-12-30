# Changelog

## v1.12+20261230.cb62c73 (2026-12-30)

# API Changelog 1.12 vs. 1.12


## API Changes

### GET /campaigns/vendors
-  added the new optional `query` request parameter `sort`


### GET /vendors/{vendorId}/authorizations
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `+amount` to the `query` request parameter `sort`
-  added the new enum value `+created_at` to the `query` request parameter `sort`
-  added the new enum value `+currency` to the `query` request parameter `sort`
-  added the new enum value `+dueDate` to the `query` request parameter `sort`
-  added the new enum value `+status` to the `query` request parameter `sort`
-  added the new enum value `-amount` to the `query` request parameter `sort`
-  added the new enum value `-created_at` to the `query` request parameter `sort`
-  added the new enum value `-currency` to the `query` request parameter `sort`
-  added the new enum value `-dueDate` to the `query` request parameter `sort`
-  added the new enum value `-status` to the `query` request parameter `sort`


### GET /vendors/{vendorId}/chargebacks
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `+amount` to the `query` request parameter `sort`
-  added the new enum value `+chargebackDate` to the `query` request parameter `sort`
-  added the new enum value `+updateDate` to the `query` request parameter `sort`
-  added the new enum value `-amount` to the `query` request parameter `sort`
-  added the new enum value `-chargebackDate` to the `query` request parameter `sort`
-  added the new enum value `-updateDate` to the `query` request parameter `sort`


### GET /vendors/{vendorId}/invoices
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `+createdAt` to the `query` request parameter `sort`
-  added the new enum value `+currency` to the `query` request parameter `sort`
-  added the new enum value `+dueDate` to the `query` request parameter `sort`
-  added the new enum value `+paymentStatus` to the `query` request parameter `sort`
-  added the new enum value `+reference` to the `query` request parameter `sort`
-  added the new enum value `+totalAmount` to the `query` request parameter `sort`
-  added the new enum value `+updatedAt` to the `query` request parameter `sort`
-  added the new enum value `-createdAt` to the `query` request parameter `sort`
-  added the new enum value `-currency` to the `query` request parameter `sort`
-  added the new enum value `-dueDate` to the `query` request parameter `sort`
-  added the new enum value `-paymentStatus` to the `query` request parameter `sort`
-  added the new enum value `-reference` to the `query` request parameter `sort`
-  added the new enum value `-totalAmount` to the `query` request parameter `sort`
-  added the new enum value `-updatedAt` to the `query` request parameter `sort`


### GET /vendors/{vendorId}/mandates
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `+createdAt` to the `query` request parameter `sort`
-  added the new enum value `+reference` to the `query` request parameter `sort`
-  added the new enum value `+status` to the `query` request parameter `sort`
-  added the new enum value `+updatedAt` to the `query` request parameter `sort`
-  added the new enum value `-createdAt` to the `query` request parameter `sort`
-  added the new enum value `-reference` to the `query` request parameter `sort`
-  added the new enum value `-status` to the `query` request parameter `sort`
-  added the new enum value `-updatedAt` to the `query` request parameter `sort`


### GET /vendors/{vendorId}/notifications
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `+created_at` to the `query` request parameter `sort`
-  added the new enum value `+importance` to the `query` request parameter `sort`
-  added the new enum value `+severity` to the `query` request parameter `sort`
-  added the new enum value `+status` to the `query` request parameter `sort`
-  added the new enum value `+type` to the `query` request parameter `sort`
-  added the new enum value `+updated_at` to the `query` request parameter `sort`
-  added the new enum value `-created_at` to the `query` request parameter `sort`
-  added the new enum value `-importance` to the `query` request parameter `sort`
-  added the new enum value `-severity` to the `query` request parameter `sort`
-  added the new enum value `-status` to the `query` request parameter `sort`
-  added the new enum value `-type` to the `query` request parameter `sort`
-  added the new enum value `-updated_at` to the `query` request parameter `sort`


### GET /webhooks
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `-createdAt` to the `query` request parameter `sort`
-  added the new enum value `-email` to the `query` request parameter `sort`
-  added the new enum value `-updatedAt` to the `query` request parameter `sort`
-  added the new enum value `-url` to the `query` request parameter `sort`
-  added the new enum value `createdAt` to the `query` request parameter `sort`
-  added the new enum value `email` to the `query` request parameter `sort`
-  added the new enum value `updatedAt` to the `query` request parameter `sort`
-  added the new enum value `url` to the `query` request parameter `sort`

## v1.12+20261222.9bcae5f (2026-12-22)

# API Changelog 1.12 vs. 1.12


## API Changes

### GET /payouts
- :warning: the `query` request parameter `order` was restricted to a list of enum values
- :warning: for the `query` request parameter `limit`, the type/format was changed from ``/`` to `number`/``
- :warning: for the `query` request parameter `limit`, the max was set to `1000.00`
- :warning: for the `query` request parameter `limit`, the min was set to `1.00`
-  added the new enum value `+created_at` to the `query` request parameter `order`
-  added the new enum value `-created_at` to the `query` request parameter `order`
-  added the new enum value `ASC` to the `query` request parameter `order`
-  added the new enum value `DESC` to the `query` request parameter `order`
-  for the `query` request parameter `order`, the type/format was generalized from ``/`` to `string`/``

## v1.12+20261222.82cdd26 (2026-12-22)

# API Changelog 1.12 vs. 1.12


## API Changes

### GET /vendors/{vendorId}/invoices
-  added the new optional `query` request parameter `amount`
-  added the new optional `query` request parameter `currency`
-  added the new optional `query` request parameter `daterange`
-  added the new optional `query` request parameter `sort`


### GET /vendors/{vendorId}/notifications
-  added the new optional `query` request parameter `status`


### GET /webhooks
-  added the new optional `query` request parameter `sort`

## v1.12+20261221.b1f2124 (2026-12-21)

# API Changelog 1.12 vs. 1.12


## API Changes

### GET /merchants/{merchantId}/feature-flags
-  added the non-success response with the status `403`


### GET /smsa/merchant/{merchantId}
-  added the new optional `query` request parameter `date`
-  added the non-success response with the status `403`

## v1.12+20261221.64b4467 (2026-12-21)

# API Changelog 1.12 vs. 1.12


## API Changes

### POST /pay-ins/checkout
- :warning: added the new `double paid` enum value to the `status` response property for the response status `201`


### GET /pay-ins/checkout/{signedLinkId}
- :warning: added the new `double paid` enum value to the `status` response property for the response status `201`


### PATCH /pay-ins/checkout/{signedLinkId}
- :warning: added the new `double paid` enum value to the `status` response property for the response status `201`


### POST /pay-ins/checkout/{signedLinkId}/expire
- :warning: added the new `double paid` enum value to the `status` response property for the response status `201`


### POST /pay-ins/{authorizationId}/reschedule
- :warning: added the new `double paid` enum value to the `status` response property for the response status `201`

## v1.12+20261220.1d7fa2b (2026-12-20)

# API Changelog 1.12 vs. 1.12


## API Changes

### GET /vendors/{vendorId}/embedded/payouts
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `+created_at` to the `query` request parameter `sort`
-  added the new enum value `-created_at` to the `query` request parameter `sort`


### GET /vendors/{vendorId}/payments
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `+created_at` to the `query` request parameter `sort`
-  added the new enum value `-created_at` to the `query` request parameter `sort`


### GET /vendors/{vendorId}/payouts-report
-  added the new optional `query` request parameter `sort`


### GET /vendors/{vendorId}/payouts/{payoutId}/transactions
- :warning: the `query` request parameter `sort` was restricted to a list of enum values
-  added the new enum value `+created_at` to the `query` request parameter `sort`
-  added the new enum value `-created_at` to the `query` request parameter `sort`

## v1.12+20261203.eea6884 (2026-12-03)

# API Changelog 1.12 vs. 1.12


## API Changes

### GET /ai/email-template-recommendation/{vendorId}/invoices/{invoiceId}
- :warning: api path removed without deprecation


### GET /ai/payment-methods-recommendation/vendor/{vendorId}/customer/{customerReference}
- :warning: api path removed without deprecation

## v1.12+20261116.6db41d0 (2026-11-16)

# API Changelog 1.12 vs. 1.12


## API Changes

### POST /pay-ins/checkout
-  added the new optional request property `discount`
-  added the optional property `discount` to the response with the `201` status


### GET /pay-ins/checkout/{signedLinkId}
-  added the optional property `discount` to the response with the `201` status


### PATCH /pay-ins/checkout/{signedLinkId}
-  added the new optional request property `discount`
-  added the optional property `discount` to the response with the `201` status


### POST /pay-ins/checkout/{signedLinkId}/expire
-  added the optional property `discount` to the response with the `201` status


### POST /pay-ins/{authorizationId}/reschedule
-  added the new optional request property `discount`
-  added the optional property `discount` to the response with the `201` status

## v1.12+20261019.d653a5c (2026-10-19)

# API Changelog 1.12 vs. 1.12


## API Changes

### POST /pay-ins/checkout
-  added the new optional request property `childcarePayments`
-  added the optional property `childcarePayments` to the response with the `201` status


### PATCH /pay-ins/checkout/{signedLinkId}
-  added the new optional request property `childcarePayments`
-  added the optional property `childcarePayments` to the response with the `201` status


### POST /pay-ins/checkout/{signedLinkId}/expire
-  added the optional property `childcarePayments` to the response with the `201` status


### POST /pay-ins/{authorizationId}/reschedule
-  added the new optional request property `childcarePayments`
-  added the optional property `childcarePayments` to the response with the `201` status


### GET /vendors
- :warning: added the new `ANTIQUE_SHOPS_SALES_OF_USED_GOODS_ANTIQUES_AND_COLLECTIBLES` enum value to the `items/category` response property for the response status `202`


### POST /vendors
- :warning: added the new `ANTIQUE_SHOPS_SALES_OF_USED_GOODS_ANTIQUES_AND_COLLECTIBLES` enum value to the `category` response property for the response status `201`
-  added the new `ANTIQUE_SHOPS_SALES_OF_USED_GOODS_ANTIQUES_AND_COLLECTIBLES` enum value to the request property `category`


### GET /vendors/{vendorId}
- :warning: added the new `ANTIQUE_SHOPS_SALES_OF_USED_GOODS_ANTIQUES_AND_COLLECTIBLES` enum value to the `category` response property for the response status `202`


### GET /vendors/{vendorId}/embedded/payouts
-  added the new enum value `Init` to the `query` request parameter `transactionType`


### POST /vendors/{vendorId}/mandates
-  added the new optional request property `rail`


### GET /vendors/{vendorId}/payments
-  added the new enum value `Init` to the `query` request parameter `transactionType`


### GET /vendors/{vendorId}/payouts/{payoutId}/transactions
-  added the new enum value `Init` to the `query` request parameter `transactionType`

## v1.12+20261005.facaa66 (2026-10-05)

# API Changelog 1.12 vs. 1.12


## API Changes

### GET /vendors/{vendorId}/embedded/payouts
-  added the new optional `query` request parameter `timezone`


### GET /vendors/{vendorId}/payments
-  added the new optional `query` request parameter `timezone`


### GET /vendors/{vendorId}/payouts/{payoutId}/transactions
-  added the new optional `query` request parameter `timezone`

## v1.12+20260617.86e6d5d (2026-06-17)

Initial published spec.

