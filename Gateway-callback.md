Gateway will send callback to merchant's website when payment is paid. Callback is GET request and contains following fields:

Parameter | Description
--- | --- 
uoid | Unique order id (merchant side)
paymentid | ID of payment on gateway

If receive a transaction and this transaction not belong to any payment, gateway will also send callback to merchant's website with following fields:

Parameter | Description
--- | --- 
from | Customer wallet address
to | Received wallet address
value | Transaction value
explorerUrl | Explore URL to check transaction information
currency | Currency
decimal | Number of decimal
id | Transaction's ID