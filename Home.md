# Full Requirement:
Create a Restful webservice to request products in category 600001506 that have a price reduction.

Use this API to obtain a list of products:

[https://jl-nonprod-syst.apigee.net/v1/categories/600001506/products?key=2ALHCAAs6ikGRBoy6eTHA58RaG097Fma](https://jl-nonprod-syst.apigee.net/v1/categories/600001506/products?key=2ALHCAAs6ikGRBoy6eTHA58RaG097Fma)

The following should be returned as Json (field names are in bold) :

An array of **products**. Each element should contain:

**productId** \&lt;String\&gt;

**title** \&lt;String\&gt;

An array of **colorSwatches**. Each element should contain:

**color** \&lt;String\&gt;

**rgbColor** \&lt;String\&gt;which is an RGB representation of the basicColor in a six digit hexadecimal format, e.g. &quot;F0A1C2&quot;.

**skuid** \&lt;String\&gt;

**nowPrice** \&lt;String\&gt; which is the price.now represented as a string, including the currency, e.g. &quot;£1.75&quot;. For values that are integer, if they are less £10 return a decimal price, otherwise show an integer price, e.g. &quot;£2.00&quot; or  &quot;£10&quot;.

**priceLabel** \&lt;String\&gt;. An optional query parm called labelType can be set to any of:

1. ShowWasNow - in which case return a string saying &quot;Was £x.xx, now £y.yyy&quot;.
2. ShowWasThenNow - in which case return a string saying &quot;Was £x.xx, then £y.yy, now £z.zzz&quot;. If the original price.then2 is not empty use that for the &quot;then&quot; price otherwise use the then1 price. If the then1 price is also empty then don&#39;t show the &quot;then&quot; price.
3. ShowPercDscount  - in which case return &quot;x% off - now £y.yy&quot;.

If the query parm is not set default to use ShowWasNow format.

In all cases use the price formatting as described for nowPrice.

The array of products should only contain products with a price reduction and should be sorted to show the highest price reduction first. Price reduction is calculated using price.was - price.now.

**Looking up RGB values**

Create a hash table or similar device to translate basicColor to RGB.

**Trapping errors with the data provided by the API:**

If there is invalid data on the input file then write out an empty string or assume a value of zero rather than throwing exceptions or creating complex error logging.

**Kotlin**

If you have experience of Kotlin you may do the exercise in Kotlin instead of Java.

**Returning the test**

Please provide a link to a GitHub repo containing the code, including any special instructions. We will be looking for code that is clean and maintainable.