# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Enumerator.ITwoKeyDictionaryEnumerator.Entry Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

The element in the dictionary at the current position of the enumerator, as a DictionaryEntry.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
TwoKeyDictionaryEntryITwoKeyDictionaryEnumerator.Entry { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property Entry As TwoKeyDictionaryEntry
	Implements ITwoKeyDictionaryEnumerator.Entry
	Get
```

**C++**<br />
``` C++
private:
virtual property TwoKeyDictionaryEntry Entry {
	TwoKeyDictionaryEntry get () sealed = ITwoKeyDictionaryEnumerator::Entry::get;
}
```

**F#**<br />
``` F#
private abstract Entry : TwoKeyDictionaryEntry with get
private override Entry : TwoKeyDictionaryEntry with get
```

<br />

#### Property Value
Type: <a href="T_Ekstrand_Collections_TwoKeyDictionaryEntry">TwoKeyDictionaryEntry</a>

#### Implements
<a href="P_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_Entry">ITwoKeyDictionaryEnumerator.Entry</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator">TwoKeyDictionary(TKeyA, TKeyB, TValue).Enumerator Structure</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />