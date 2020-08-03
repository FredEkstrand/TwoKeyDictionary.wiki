# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Item Property (Object)
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets or sets the value with the specified key.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public Object this[
	Object key
] { get; set; }
```

**VB**<br />
``` VB
Public Default Property Item ( 
	key As Object
) As Object
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property Object^ default[Object^ key] {
	Object^ get (Object^ key) sealed;
	void set (Object^ key, Object^ value) sealed;
}
```

**F#**<br />
``` F#
abstract Item : Object with get, set
override Item : Object with get, set
```

<br />

#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: System.Object<br /></dd></dl>

#### Return Value
Type: Object<br />

#### Implements
<a href="P_Ekstrand_Collections_ITwoKeyDictionary_Item">ITwoKeyDictionary.Item(Object)</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Item">Item Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />