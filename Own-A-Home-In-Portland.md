## What can you afford?

http://www.bankrate.com/calculators/mortgages/income-required-mortgage-ca/income-required-mortgage-calculator.aspx

```javascript
function m(numk) {
    document.getElementById('KJE-LOAN_AMOUNT').value = "$" + numk + ",000";
    var evt = document.createEvent("HTMLEvents");
    evt.initEvent("change", false, true);
    document.getElementById('KJE-LOAN_AMOUNT').dispatchEvent(evt);
    evt = document.createEvent("HTMLEvents");
    evt.initEvent("click", false, true);
    document.getElementById('KJEViewReport').dispatchEvent(evt);
    return Number(document.querySelector(
        '.KJEScheduleTable[summary="Periodic Schedule"]'
    ).children[0].children[1].children[2].innerText.replace("$", "".replace(",", "")));
}
```

In the console.

```javascript
m(80) for monthly payment on $80k
```


## City Paperwork

1. [Permitting](https://www.portlandoregon.gov/bds/36665#cid_414219)
2. [Construction Form](https://www.portlandoregon.gov/bds/article/71706)
3. [Zoning R10](https://www.portlandoregon.gov/bps/article/53295)
4. [Zoning](https://www.portlandoregon.gov/bps/title33_complete_print.pdf)
5. [Property Zoning](https://www.portlandmaps.com/detail/zoning/)
6. [Manufactured Home Plan Review](https://www.portlandoregon.gov/bds/article/102903)
7. [Buying, Selling, and Setting Up a New Manufactured Structure](https://multco.us/assessment-taxation/buying-selling-and-setting-new-manufactured-structure)
8. [Taxes and Forms for Buying Manufactured Home](http://www.oregon.gov/bcd/man-home-own/Pages/man-home-owner.aspx)
9. [Manufactured Home Buying Form Documentation](http://www.oregon.gov/bcd/man-home-own/Documents/ManHomeOwnDocTransacGuideInteractive.pdf)
10. [Manufactured Home Ownership Document Application for New and Used Homes](http://www.oregon.gov/bcd/FormsLibrary/2952.pdf)
11. [Application For Recording Manufactured Home As Real Property](http://www.oregon.gov/bcd/Formslibrary/5176.pdf)