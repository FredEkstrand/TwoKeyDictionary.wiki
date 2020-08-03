# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Contains Method (TwoKeyValueTriple(*TKeyA*, *TKeyB*, *TValue*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Determines whether the ICollection<T> contains a specific key and value.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool Contains(
	TwoKeyValueTriple<TKeyA, TKeyB, TValue> item
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	item As TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool Contains(
	TwoKeyValueTriple<TKeyA, TKeyB, TValue> item
) sealed
```

**F#**<br />
``` F#
abstract Contains : 
        item : TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue> -> bool 
override Contains : 
        item : TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue> -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyValueTriple_3">Ekstrand.Collections.Generic.TwoKeyValueTriple</a>(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a>)<br />The KeyValuePair<TKeyA,TKeyB,TValue> structure to locate in the ICollection<T>.</dd></dl>

#### Return Value
Type: Boolean<br />\[Missing <returns> documentation for "M:Ekstrand.Collections.Generic.TwoKeyDictionary`3.Contains(Ekstrand.Collections.Generic.TwoKeyValueTriple{`0,`1,`2})"\]

#### Implements
ICollection(T).Contains(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Contains">Contains Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />