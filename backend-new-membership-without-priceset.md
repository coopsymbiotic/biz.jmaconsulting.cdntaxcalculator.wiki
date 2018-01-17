### Base configuration

* Tax Account with a tax rate of 99%
* `biz.jmaconsulting.cdntaxcalculator/civicrm_constants.local.php` sets a 5% tax for Quebec

### New membership

* Send a confirmation receipt email (so that we can later double-check the email).
* [x] Verify the total amount and tax amount displayed.

![](https://www.bidon.ca/files/tmp/cdntax/membership-no-priceset.jpg)

### View contribution

* [x] View the resulting contribution (Contact -> Contribution/Payments -> View contribution), to ensure that the total tax amount and total contribution amount are OK.

![](https://www.bidon.ca/files/tmp/cdntax/membership-no-priceset-2.jpg)

### Contribution email receipt

* [x] Verify the tax amount, tax rate, total amount.

![](https://www.bidon.ca/files/tmp/cdntax/membership-no-priceset-3.jpg)