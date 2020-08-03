# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Remove Method (TwoKeyValueTriple(*TKeyA*, *TKeyB*, *TValue*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Removes a A-key, B-key and value from the dictionary.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool Remove(
	TwoKeyValueTriple<TKeyA, TKeyB, TValue> item
)
```

**VB**<br />
``` VB
Public Function Remove ( 
	item As TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)
) As Boolean
```

**C++**<br />
``` C++
public:
virtual bool Remove(
	TwoKeyValueTriple<TKeyA, TKeyB, TValue> item
) sealed
```

**F#**<br />
``` F#
abstract Remove : 
        item : TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue> -> bool 
override Remove : 
        item : TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue> -> bool 
```

<br />

#### Parameters
&nbsp;<dl><dt>item</dt><dd>Type: <a href="T_Ekstrand_Collections_Generic_TwoKeyValueTriple_3">Ekstrand.Collections.Generic.TwoKeyValueTriple</a>(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a>)<br />The TwoKeyValueTriple<TKeyA,TKeyB,TValue> structure representing the key and value to remove from the Dictionary<TKeyA,TKeyB,TValue>.</dd></dl>

#### Return Value
Type: Boolean<br />true if the key and value represented by TwoKeyValueTriple is successfully found and removed; otherwise, false. This method returns false if keyValuePair is not found in the ICollection<T>.

#### Implements
ICollection(T).Remove(T)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Remove">Remove Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />