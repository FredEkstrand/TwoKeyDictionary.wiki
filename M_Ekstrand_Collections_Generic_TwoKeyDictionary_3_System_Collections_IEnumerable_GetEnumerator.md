# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).IEnumerable.GetEnumerator Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Returns an enumerator that iterates through the Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
IEnumeratorIEnumerable.GetEnumerator()
```

**VB**<br />
``` VB
Private Function GetEnumerator As IEnumerator
	Implements IEnumerable.GetEnumerator
```

**C++**<br />
``` C++
private:
virtual IEnumerator^ GetEnumerator() sealed = IEnumerable::GetEnumerator
```

**F#**<br />
``` F#
private abstract GetEnumerator : unit -> IEnumerator 
private override GetEnumerator : unit -> IEnumerator 
```

<br />

#### Return Value
Type: IEnumerator<br />>A Dictionary<TKeyA,TKeyB,TValue>.Enumerator structure for the Dictionary<TKeyA,TKeyB,TValue>.

#### Implements
IEnumerable.GetEnumerator()<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />