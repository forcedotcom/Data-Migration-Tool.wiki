### 1. Avoid certain fields in migration
You may have requirement to not copy certain fields in target org. Add such fields in "unmappedFields" property array. Tool will not migrate the value of IsStandard field from source to target org.

<pre>
[
  {
    "parent": "Pricebook2",
    "unmappedFields": ["IsStandard"],
  }
}
</pre>

### 2. Filter records.
Use "where" clause to filter records. Below JSON mapping will only migrate Pricebook2 where IsStandard is false.

<pre>
[
  {
    "parent": "Pricebook2",
    "where": " IsStandard = false "
  }
}
</pre>

### 3. Set certain fields to null in Target org
Below mapping will set PriceBook__c field value to null in the target org.

<pre>
[
  {
    "parent": "PriceList__c",
    "nullable": ["PriceBook__c"]
  }
}
</pre>

### 4. Data masking
To mask certain field value, add them to "maskedFields" array.

<pre>
[
  {
    "parent": "Super_Secret_Object__c",
    "maskedFields": ["Amount__c", "Stage__c"]
  }
}
</pre>

