# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyBCollection.ICollection(*TKeyB*).Contains Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the ICollection<T> contains a specific value.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
bool ICollection<TKeyB>.Contains(
	TKeyB item
)
```

**VB**<br />
``` VB
Private Function Contains ( 
	item As TKeyB
) As Boolean Implements ICollection(Of TKeyB).Contains
```

**C++**<br />
``` C++
private:
virtual bool Contains(
	TKeyB item
) sealed = ICollection<TKeyB>::Contains
```

**F#**<br />
``` F#
private abstract Contains : 
        item : 'TKeyB -> bool 
private override Contains : 
        item : 'TKeyB -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a><br />The object to locate in the ICollection<T>.</dd></dl>

#### Return Value
Type: Boolean<br />true if item is found in the ICollection<T>; otherwise, false.

#### Implements
ICollection(T).Contains(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyBCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />