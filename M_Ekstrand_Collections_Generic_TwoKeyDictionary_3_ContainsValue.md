# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ContainsValue Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the Dictionary<TKeyA,TKeyB,TValue> contains a specific value.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool ContainsValue(
	TValue value
)
```

**VB**<br />
``` VB
Public Function ContainsValue ( 
	value As TValue
) As Boolean
```

**C++**<br />
``` C++
public:
bool ContainsValue(
	TValue value
)
```

**F#**<br />
``` F#
member ContainsValue : 
        value : 'TValue -> bool 

```

<br />

#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a><br />The value to locate in the Dictionary<TKeyA,TKeyB,TValue>. The value can be null for reference types.</dd></dl>

#### Return Value
Type: Boolean<br />true if theDictionary<TKeyA,TKeyB,TValue> contains an element with the specified value; otherwise, false.

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />