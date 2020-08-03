# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).TryGetValueKeyB Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the value associated with the specified B-key.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool TryGetValueKeyB(
	TKeyB keyB,
	out TValue value
)
```

**VB**<br />
``` VB
Public Function TryGetValueKeyB ( 
	keyB As TKeyB,
	<OutAttribute> ByRef value As TValue
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool TryGetValueKeyB(
	TKeyB keyB, 
	[OutAttribute] TValue% value
) sealed
```

**F#**<br />
``` F#
abstract TryGetValueKeyB : 
        keyB : 'TKeyB * 
        value : 'TValue byref -> bool 
override TryGetValueKeyB : 
        keyB : 'TKeyB * 
        value : 'TValue byref -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>keyB</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a><br />The key of the value to get.</dd><dt>value</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a><br />When this method returns, contains the value associated with the specified key, if the key is found; otherwise, the default value for the type of the value parameter. This parameter is passed uninitialized.</dd></dl>

#### Return Value
Type: Boolean<br />true if the Dictionary<TKeyA,TKeyB,TValue> contains an element with the specified key; otherwise, false.

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />