# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ValueCollection.ICollection(*TValue*).Contains Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the ICollection<T> contains a specific value.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
bool ICollection<TValue>.Contains(
	TValue item
)
```

**VB**<br />
``` VB
Private Function Contains ( 
	item As TValue
) As Boolean Implements ICollection(Of TValue).Contains
```

**C++**<br />
``` C++
private:
virtual bool Contains(
	TValue item
) sealed = ICollection<TValue>::Contains
```

**F#**<br />
``` F#
private abstract Contains : 
        item : 'TValue -> bool 
private override Contains : 
        item : 'TValue -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a><br />\[Missing <param name="item"/> documentation for "M:Ekstrand.Collections.Generic.TwoKeyDictionary`3.ValueCollection.System#Collections#Generic#ICollection{TValue}#Contains(`2)"\]</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:Ekstrand.Collections.Generic.TwoKeyDictionary`3.ValueCollection.System#Collections#Generic#ICollection{TValue}#Contains(`2)"\]

#### Implements
ICollection(T).Contains(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).ValueCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />