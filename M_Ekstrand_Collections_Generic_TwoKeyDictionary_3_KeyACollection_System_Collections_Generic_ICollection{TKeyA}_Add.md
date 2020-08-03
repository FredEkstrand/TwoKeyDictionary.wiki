# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyACollection.ICollection(*TKeyA*).Add Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds an item to the ICollection<T>. This implementation always throws NotSupportedException.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
void ICollection<TKeyA>.Add(
	TKeyA item
)
```

**VB**<br />
``` VB
Private Sub Add ( 
	item As TKeyA
) Implements ICollection(Of TKeyA).Add
```

**C++**<br />
``` C++
private:
virtual void Add(
	TKeyA item
) sealed = ICollection<TKeyA>::Add
```

**F#**<br />
``` F#
private abstract Add : 
        item : 'TKeyA -> unit 
private override Add : 
        item : 'TKeyA -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a><br />The object to add to the ICollection<T>.</dd></dl>

#### Implements
ICollection(T).Add(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyACollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />