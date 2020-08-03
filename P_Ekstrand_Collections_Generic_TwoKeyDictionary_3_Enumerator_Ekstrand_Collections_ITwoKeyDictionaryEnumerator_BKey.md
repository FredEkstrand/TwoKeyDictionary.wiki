# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Enumerator.ITwoKeyDictionaryEnumerator.BKey Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the B-key of the element at the current position of the enumerator.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
ObjectITwoKeyDictionaryEnumerator.BKey { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property BKey As Object
	Implements ITwoKeyDictionaryEnumerator.BKey
	Get
```

**C++**<br />
``` C++
private:
virtual property Object^ BKey {
	Object^ get () sealed = ITwoKeyDictionaryEnumerator::BKey::get;
}
```

**F#**<br />
``` F#
private abstract BKey : Object with get
private override BKey : Object with get
```

<br />

#### Property Value
Type: Object

#### Implements
<a href="P_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_BKey">ITwoKeyDictionaryEnumerator.BKey</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>InvalidOperationException</td><td>The enumerator is positioned before the first element of the collection or after the last element.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator">TwoKeyDictionary(TKeyA, TKeyB, TValue).Enumerator Structure</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />