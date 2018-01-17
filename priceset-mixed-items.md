### Base configuration

* We have a Tax Account with a tax rate of 99%
* `biz.jmaconsulting.cdntaxcalculator/civicrm_constants.local.php` sets a 5% tax for Quebec

### Front-end Main form

* [x] Tax is 5%

![](https://www.bidon.ca/files/tmp/cdntax/priceset-mixed-items-01.jpg)

### Confirmation page

* [x] Tax is 5%
* [x] Fee is 195.50 + 9.78 = 235.28
* [x] "GST QC 1234.." is shown, because my contact record lives in Quebec
* [x] The line-item tax amounts match with the total taxes line.

![](https://www.bidon.ca/files/tmp/cdntax/priceset-mixed-items-02.jpg)

### Thank you page

* [x] Tax is 5%
* [x] Fee is 195.50 + 9.78 = 235.28
* [x] "GST QC 1234.." is shown, because my contact record lives in Quebec
* [x] The line-item tax amounts match with the total taxes line.

![](https://www.bidon.ca/files/tmp/cdntax/priceset-mixed-items-03.jpg)

### Email receipt

* [x] Tax is 5%
* [x] Fee is 195.50 + 9.78 = 235.28
* [x] The line-item tax amounts match with the total taxes line.
* [ ] TODO: "GST QC 1234.." is shown, because my contact record lives in Quebec
* [ ] TODO: The "Tax Rate" normally shown in the line-item is wrong. It will show 99%. For now, we are removing it from the Message Template. We also rename "Tax Rate" to just "Tax".

![](https://www.bidon.ca/files/tmp/cdntax/priceset-mixed-items-04.jpg)

### View Contribution from the backend

* [x] Tax is 5%
* [x] Fee is 195.50 + 9.78 = 235.28
* [x] The Tax Rate in the line-items is 5%
* [x] The tax amounts match: sum(lineItems), Total Tax Amount (under the lineitems), and the Total Sales Tax Amount (above the Net Amount).
* [x] NB: the Net Amount includes taxes (but not payment processor fees). This is odd, but CiviCRM has always been that way since taxes were added.

![](https://www.bidon.ca/files/tmp/cdntax/priceset-mixed-items-04.jpg)