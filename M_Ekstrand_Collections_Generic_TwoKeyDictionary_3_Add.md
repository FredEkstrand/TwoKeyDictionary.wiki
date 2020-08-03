# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Add Method (TwoKeyValueTriple(*TKeyA*, *TKeyB*, *TValue*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Adds the specified value to the ICollection<T> with the specified key.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void Add(
	TwoKeyValueTriple<TKeyA, TKeyB, TValue> item
)
```

**VB**<br />
``` VB
Public Sub Add ( 
	item As TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)
)
```

**C++**<br />
``` C++
public:
virtual void Add(
	TwoKeyValueTriple<TKeyA, TKeyB, TValue> item
) sealed
```

**F#**<br />
``` F#
abstract Add : 
        item : TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue> -> unit 
override Add : 
        item : TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue> -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyValueTriple_3">Ekstrand.Collections.Generic.TwoKeyValueTriple</a>(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a>)<br />The TwoKeyValueTriple<TKeyA,TKeyB,TValue> structure representing the key and value to add to the Dictionary<TKeyA,TKeyB,TValue>.</dd></dl>

#### Implements
ICollection(T).Add(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Add">Add Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />