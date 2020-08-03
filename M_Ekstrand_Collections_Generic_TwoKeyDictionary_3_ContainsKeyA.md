# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ContainsKeyA Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the Dictionary<TKeyA,TKeyB,TValue> contains the specified A-key.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool ContainsKeyA(
	TKeyA keyA
)
```

**VB**<br />
``` VB
Public Function ContainsKeyA ( 
	keyA As TKeyA
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool ContainsKeyA(
	TKeyA keyA
) sealed
```

**F#**<br />
``` F#
abstract ContainsKeyA : 
        keyA : 'TKeyA -> bool 
override ContainsKeyA : 
        keyA : 'TKeyA -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>keyA</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a><br />The A-key to locate in the Dictionary<TKeyA,TKeyB,TValue>.</dd></dl>

#### Return Value
Type: Boolean<br />true if the TwoKeyDictionary<TKeyA,TKeyB,TValue> contains an element with the specified key; otherwise, false.

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />