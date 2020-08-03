# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyBCollection.IEnumerable(*TKeyB*).GetEnumerator Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an enumerator that iterates through a collection.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
IEnumerator<TKeyB> IEnumerable<TKeyB>.GetEnumerator()
```

**VB**<br />
``` VB
Private Function GetEnumerator As IEnumerator(Of TKeyB)
	Implements IEnumerable(Of TKeyB).GetEnumerator
```

**C++**<br />
``` C++
private:
virtual IEnumerator<TKeyB>^ GetEnumerator() sealed = IEnumerable<TKeyB>::GetEnumerator
```

**F#**<br />
``` F#
private abstract GetEnumerator : unit -> IEnumerator<'TKeyB> 
private override GetEnumerator : unit -> IEnumerator<'TKeyB> 
```

<br />

#### Return Value
Type: IEnumerator(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>)<br />An IEnumerator that can be used to iterate through the collection.

#### Implements
IEnumerable(T).GetEnumerator()<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyBCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />