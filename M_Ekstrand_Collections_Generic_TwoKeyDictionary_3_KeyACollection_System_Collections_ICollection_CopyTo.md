# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyACollection.ICollection.CopyTo Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Copies the elements of the ICollection to an Array, starting at a particular Array index.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
void ICollection.CopyTo(
	Array array,
	int index
)
```

**VB**<br />
``` VB
Private Sub CopyTo ( 
	array As Array,
	index As Integer
) Implements ICollection.CopyTo
```

**C++**<br />
``` C++
private:
virtual void CopyTo(
	Array^ array, 
	int index
) sealed = ICollection::CopyTo
```

**F#**<br />
``` F#
private abstract CopyTo : 
        array : Array * 
        index : int -> unit 
private override CopyTo : 
        array : Array * 
        index : int -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: System.Array<br />The one-dimensional Array that is the destination of the elements copied from ICollection. The Array must have zero-based indexing.</dd><dt>index</dt><dd>Type: System.Int32<br />The zero-based index in array at which copying begins.</dd></dl>

#### Implements
ICollection.CopyTo(Array, Int32)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyACollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />