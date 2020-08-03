# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Add Method (*TKeyA*, *TKeyB*, *TValue*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds the specified key and value to the dictionary.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Add(
	TKeyA keyA,
	TKeyB keyB,
	TValue value
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	keyA As TKeyA,
	keyB As TKeyB,
	value As TValue
)
```

**C++**<br />
``` C++
public:
virtual void Add(
	TKeyA keyA, 
	TKeyB keyB, 
	TValue value
) sealed
```

**F#**<br />
``` F#
abstract Add : 
        keyA : 'TKeyA * 
        keyB : 'TKeyB * 
        value : 'TValue -> unit 
override Add : 
        keyA : 'TKeyA * 
        keyB : 'TKeyB * 
        value : 'TValue -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>keyA</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a><br />The A-key of the element to add.</dd><dt>keyB</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a><br />The B-key of the element to add.</dd><dt>value</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a><br />The value of the element to add. The value can be null for reference types.</dd></dl>

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Add">Add Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />