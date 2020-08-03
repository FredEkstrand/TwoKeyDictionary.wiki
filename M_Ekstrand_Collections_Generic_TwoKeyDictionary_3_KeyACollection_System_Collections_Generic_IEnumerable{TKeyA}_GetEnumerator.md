# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyACollection.IEnumerable(*TKeyA*).GetEnumerator Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an enumerator that iterates through a collection.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
IEnumerator<TKeyA> IEnumerable<TKeyA>.GetEnumerator()
```

**VB**<br />
``` VB
Private Function GetEnumerator As IEnumerator(Of TKeyA)
	Implements IEnumerable(Of TKeyA).GetEnumerator
```

**C++**<br />
``` C++
private:
virtual IEnumerator<TKeyA>^ GetEnumerator() sealed = IEnumerable<TKeyA>::GetEnumerator
```

**F#**<br />
``` F#
private abstract GetEnumerator : unit -> IEnumerator<'TKeyA> 
private override GetEnumerator : unit -> IEnumerator<'TKeyA> 
```

<br />

#### Return Value
Type: IEnumerator(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a>)<br />An IEnumerator that can be used to iterate through the collection.

#### Implements
IEnumerable(T).GetEnumerator()<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyACollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />