Payment process workflow:
1. Merchant's website show cart page to customer.
2. Customer ask for checkout.
3. Merchant's website get list accepted crytocurrencies (by sending request to API endpoint `/website/{id}`) and show to customer.
4. Customer select cryptocurrency they want to pay with, enter name, shipping address and other information to process payment.
5. Merchant's website collect above information and send POST request to API endpoint `payment/create` to create new payment.
6. Gateway create payment and provide payment data (including QrCode) to merchant's website.
7. Merchant's website show QRCode to customer.
8. Customer use EzDeFi app or any other app to scan QRCode and pay.
9. Gateway send [callback](https://github.com/jenhacool/ezdefi-document/wiki/Gateway-callback) to merchant's website when receive transaction.
10. Merchant's website use data from callback to validate and process order.