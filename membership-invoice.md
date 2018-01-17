### Base configuration

* We have a Tax Account with a tax rate of 99%
* `biz.jmaconsulting.cdntaxcalculator/civicrm_constants.local.php` sets a 5% tax for Quebec

### Create an invoice

* From the backend, create a new membership with a payment
* Go to the contact's dashboard
* Click "View PDF" (might be "View Invoice", we usually rename to "View PDF").

### View invoice

* [x] Ensure that the unit amount, total amount, tax amounts are OK.
* [ ] TODO: Remove the tax % from the invoice (both from the line-item and from the totals)
* [ ] TODO: Show the tax numbers somewhere on the invoice (GST 123456789)

![](https://www.bidon.ca/files/tmp/cdntax/invoice-membership.jpg)