# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).RemoveKeyB Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Removes the value with the specified B-key from the Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool RemoveKeyB(
	TKeyB keyB
)
```

**VB**<br />
``` VB
Public Function RemoveKeyB ( 
	keyB As TKeyB
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool RemoveKeyB(
	TKeyB keyB
) sealed
```

**F#**<br />
``` F#
abstract RemoveKeyB : 
        keyB : 'TKeyB -> bool 
override RemoveKeyB : 
        keyB : 'TKeyB -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>keyB</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a><br />The key of the element to remove.</dd></dl>

#### Return Value
Type: Boolean<br />true if the element is successfully found and removed; otherwise, false. This method returns false if key is not found in the Dictionary<TKeyA,TKeyB,TValue>.

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />