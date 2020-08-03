# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Item Property (*TKeyB*)
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets or sets the value associated with the specified B-key.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public TValue this[
	TKeyB key
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	key As TKeyB
) As TValue
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property TValue default[TKeyB key] {
	TValue get (TKeyB key) sealed;
	void set (TKeyB key, TValue value) sealed;
}
```

**F#**<br />
``` F#
abstract Item : 'TValue with get, set
override Item : 'TValue with get, set
```

<br />

#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a><br /></dd></dl>

#### Return Value
Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Item">Item Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />