# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).CopyTo Method (TwoKeyValueTriple(*TKeyA*, *TKeyB*, *TValue*)[], Int32)
 _**\[This is preliminary documentation and is subject to change.\]**_

Copies the elements of the ICollection<T> to an array of type TwoKeyValueTriple<TKeyA,TKeyB,TValue>, starting at the specified array index.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void CopyTo(
	TwoKeyValueTriple<TKeyA, TKeyB, TValue>[] array,
	int index
)
```

**VB**<br />
``` VB
Public Sub CopyTo ( 
	array As TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)(),
	index As Integer
)
```

**C++**<br />
``` C++
public:
virtual void CopyTo(
	array<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>^ array, 
	int index
) sealed
```

**F#**<br />
``` F#
abstract CopyTo : 
        array : TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue>[] * 
        index : int -> unit 
override CopyTo : 
        array : TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue>[] * 
        index : int -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>array</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyValueTriple_3">Ekstrand.Collections.Generic.TwoKeyValueTriple</a>(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a>)[]<br />The one-dimensional array of type TwoKeyValueTriple<TKeyA,TKeyB,TValue> that is the destination of the TwoKeyValueTriple<TKeyA,TKeyB,TValue> elements copied from the ICollection<T>. The array must have zero-based indexing.</dd><dt>index</dt><dd>Type: System.Int32<br />The zero-based index in array at which copying begins.</dd></dl>

#### Implements
ICollection(T).CopyTo(T[], Int32)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3_CopyTo">CopyTo Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />