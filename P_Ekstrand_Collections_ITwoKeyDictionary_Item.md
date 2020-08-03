# ITwoKeyDictionary.Item Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets or sets the element with the specified key.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections">Ekstrand.Collections</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
Object this[
	Object key
] { get; set; }
```

**VB**<br />
``` VB
Default Property Item ( 
	key As Object
) As Object
	Get
	Set
```

**C++**<br />
``` C++
property Object^ default[Object^ key] {
	Object^ get (Object^ key);
	void set (Object^ key, Object^ value);
}
```

**F#**<br />
``` F#
abstract Item : Object with get, set

```

<br />

#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: System.Object<br />The key of the element to get or set.</dd></dl>

#### Return Value
Type: Object<br />The element with the specified key.

## See Also


#### Reference
<a href="T_Ekstrand_Collections_ITwoKeyDictionary">ITwoKeyDictionary Interface</a><br /><a href="N_Ekstrand_Collections">Ekstrand.Collections Namespace</a><br />