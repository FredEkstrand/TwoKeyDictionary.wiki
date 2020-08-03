# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ValueCollection.CopyTo Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Copies the elements of the ICollection to an Array, starting at a particular Array index.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	TValue[] array,
	int index
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As TValue(),
	index As Integer
)
```

**C++**<br />
``` C++
public:
virtual void CopyTo(
	array<TValue>^ array, 
	int index
) sealed
```

**F#**<br />
``` F#
abstract CopyTo : 
        array : 'TValue[] * 
        index : int -> unit 
override CopyTo : 
        array : 'TValue[] * 
        index : int -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a>[]<br />The one-dimensional Array that is the destination of the elements copied from ICollection. The Array must have zero-based indexing.</dd><dt>index</dt><dd>Type: System.Int32<br />The zero-based index in array at which copying begins.</dd></dl>

#### Implements
ICollection(T).CopyTo(T[], Int32)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).ValueCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />