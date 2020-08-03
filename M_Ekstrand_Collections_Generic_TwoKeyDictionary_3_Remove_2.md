# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Remove Method (*TKeyA*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Removes the value with the specified A-key from the Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool Remove(
	TKeyA key
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	key As TKeyA
) As Boolean
```

**C++**<br />
``` C++
public:
bool Remove(
	TKeyA key
)
```

**F#**<br />
``` F#
member Remove : 
        key : 'TKeyA -> bool 

```

<br />

#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a><br />The key of the element to remove.</dd></dl>

#### Return Value
Type: Boolean<br />true if the element is successfully found and removed; otherwise, false. This method returns false if key is not found in the Dictionary<TKeyA,TKeyB,TValue>.

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Remove">Remove Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />