# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ValueCollection.IEnumerable(*TValue*).GetEnumerator Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an enumerator that iterates through a collection.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
IEnumerator<TValue> IEnumerable<TValue>.GetEnumerator()
```

**VB**<br />
``` VB
Private Function GetEnumerator As IEnumerator(Of TValue)
	Implements IEnumerable(Of TValue).GetEnumerator
```

**C++**<br />
``` C++
private:
virtual IEnumerator<TValue>^ GetEnumerator() sealed = IEnumerable<TValue>::GetEnumerator
```

**F#**<br />
``` F#
private abstract GetEnumerator : unit -> IEnumerator<'TValue> 
private override GetEnumerator : unit -> IEnumerator<'TValue> 
```

<br />

#### Return Value
Type: IEnumerator(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TValue*</a>)<br />An IEnumerator<T> that can be used to iterate through the collection.

#### Implements
IEnumerable(T).GetEnumerator()<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).ValueCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />