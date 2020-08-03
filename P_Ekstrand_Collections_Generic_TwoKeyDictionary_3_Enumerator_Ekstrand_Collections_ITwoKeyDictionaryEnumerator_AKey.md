# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Enumerator.ITwoKeyDictionaryEnumerator.AKey Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets the A-key of the element at the current position of the enumerator.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
ObjectITwoKeyDictionaryEnumerator.AKey { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property AKey As Object
	Implements ITwoKeyDictionaryEnumerator.AKey
	Get
```

**C++**<br />
``` C++
private:
virtual property Object^ AKey {
	Object^ get () sealed = ITwoKeyDictionaryEnumerator::AKey::get;
}
```

**F#**<br />
``` F#
private abstract AKey : Object with get
private override AKey : Object with get
```

<br />

#### Property Value
Type: Object

#### Implements
<a href="P_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_AKey">ITwoKeyDictionaryEnumerator.AKey</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>InvalidOperationException</td><td>The enumerator is positioned before the first element of the collection or after the last element.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator">TwoKeyDictionary(TKeyA, TKeyB, TValue).Enumerator Structure</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />