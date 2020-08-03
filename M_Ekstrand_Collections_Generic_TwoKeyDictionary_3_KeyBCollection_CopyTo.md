# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyBCollection.CopyTo Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Copies the Dictionary<TKeyA,TKeyB,TValue>.KeyBCollection elements to an existing one-dimensional Array, starting at the specified array index.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	TKeyB[] array,
	int index
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As TKeyB(),
	index As Integer
)
```

**C++**<br />
``` C++
public:
virtual void CopyTo(
	array<TKeyB>^ array, 
	int index
) sealed
```

**F#**<br />
``` F#
abstract CopyTo : 
        array : 'TKeyB[] * 
        index : int -> unit 
override CopyTo : 
        array : 'TKeyB[] * 
        index : int -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>[]<br />The one-dimensional Array that is the destination of the elements copied from Dictionary<TKeyA,TKeyB,TValue>.KeyBCollection. The Array must have zero-based indexing.</dd><dt>index</dt><dd>Type: System.Int32<br />The zero-based index in array at which copying begins.</dd></dl>

#### Implements
ICollection(T).CopyTo(T[], Int32)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyBCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />