# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ValueCollection.ICollection(*TValue*).Add Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds an item to the ICollection<T>. This implementation always throws NotSupportedException.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
void ICollection<TValue>.Add(
	TValue item
)
```

**VB**<br />
``` VB
Private Sub Add ( 
	item As TValue
) Implements ICollection(Of TValue).Add
```

**C++**<br />
``` C++
private:
virtual void Add(
	TValue item
) sealed = ICollection<TValue>::Add
```

**F#**<br />
``` F#
private abstract Add : 
        item : 'TValue -> unit 
private override Add : 
        item : 'TValue -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a><br />The object to add to the ICollection<T>.</dd></dl>

#### Implements
ICollection(T).Add(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).ValueCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />