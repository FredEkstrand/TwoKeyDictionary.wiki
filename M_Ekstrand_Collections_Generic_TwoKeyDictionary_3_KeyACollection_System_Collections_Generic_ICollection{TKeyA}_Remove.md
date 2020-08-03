# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyACollection.ICollection(*TKeyA*).Remove Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Removes the first occurrence of a specific object from the ICollection<T>. This implementation always throws NotSupportedException.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
bool ICollection<TKeyA>.Remove(
	TKeyA item
)
```

**VB**<br />
``` VB
Private Function Remove ( 
	item As TKeyA
) As Boolean Implements ICollection(Of TKeyA).Remove
```

**C++**<br />
``` C++
private:
virtual bool Remove(
	TKeyA item
) sealed = ICollection<TKeyA>::Remove
```

**F#**<br />
``` F#
private abstract Remove : 
        item : 'TKeyA -> bool 
private override Remove : 
        item : 'TKeyA -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a><br />The object to remove from the ICollection<T>.</dd></dl>

#### Return Value
Type: Boolean<br />true if item was successfully removed from the ICollection<T>; otherwise, false. This method also returns false if item was not found in the original ICollection<T>.

#### Implements
ICollection(T).Remove(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyACollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />