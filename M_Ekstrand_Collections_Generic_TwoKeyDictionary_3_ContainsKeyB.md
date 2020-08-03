# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ContainsKeyB Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the Dictionary<TKeyA,TKeyB,TValue> contains the specified B-key.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool ContainsKeyB(
	TKeyB keyB
)
```

**VB**<br />
``` VB
Public Function ContainsKeyB ( 
	keyB As TKeyB
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool ContainsKeyB(
	TKeyB keyB
) sealed
```

**F#**<br />
``` F#
abstract ContainsKeyB : 
        keyB : 'TKeyB -> bool 
override ContainsKeyB : 
        keyB : 'TKeyB -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>keyB</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a><br />The B-key to locate in the Dictionary<TKeyA,TKeyB,TValue>.</dd></dl>

#### Return Value
Type: Boolean<br />true if the TwoKeyDictionary<TKeyA,TKeyB,TValue> contains an element with the specified key; otherwise, false.

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />