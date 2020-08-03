# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).GetEnumerator Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an enumerator that iterates through the Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public IEnumerator<TwoKeyValueTriple<TKeyA, TKeyB, TValue>> GetEnumerator()
```

**VB**<br />
``` VB
Public Function GetEnumerator As IEnumerator(Of TwoKeyValueTriple(Of TKeyA, TKeyB, TValue))
```

**C++**<br />
``` C++
public:
virtual IEnumerator<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>^ GetEnumerator() sealed
```

**F#**<br />
``` F#
abstract GetEnumerator : unit -> IEnumerator<TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue>> 
override GetEnumerator : unit -> IEnumerator<TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue>> 
```

<br />

#### Return Value
Type: IEnumerator(<a href="T_Ekstrand_Collections_Generic_TwoKeyValueTriple_3">TwoKeyValueTriple</a>(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>, <a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a>))<br />A TwoKeyValueTriple<TKeyA,TKeyB,TValue>. Enumerator structure for the Dictionary<TKeyA,TKeyB,TValue>.

#### Implements
IEnumerable(T).GetEnumerator()<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />