# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyACollection.ICollection(*TKeyA*).Contains Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the ICollection<T> contains a specific value.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
bool ICollection<TKeyA>.Contains(
	TKeyA item
)
```

**VB**<br />
``` VB
Private Function Contains ( 
	item As TKeyA
) As Boolean Implements ICollection(Of TKeyA).Contains
```

**C++**<br />
``` C++
private:
virtual bool Contains(
	TKeyA item
) sealed = ICollection<TKeyA>::Contains
```

**F#**<br />
``` F#
private abstract Contains : 
        item : 'TKeyA -> bool 
private override Contains : 
        item : 'TKeyA -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a><br />The object to locate in the ICollection<T>.</dd></dl>

#### Return Value
Type: Boolean<br />true if item is found in the ICollection<T>; otherwise, false.

#### Implements
ICollection(T).Contains(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyACollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />