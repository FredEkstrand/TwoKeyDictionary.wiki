# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyBCollection.ICollection(*TKeyB*).IsReadOnly Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets a value indicating whether the ICollection<T> is read-only.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
bool ICollection<TKeyB>.IsReadOnly { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property IsReadOnly As Boolean
	Implements ICollection(Of TKeyB).IsReadOnly
	Get
```

**C++**<br />
``` C++
private:
virtual property bool IsReadOnly {
	bool get () sealed = ICollection<TKeyB>::IsReadOnly::get;
}
```

**F#**<br />
``` F#
private abstract IsReadOnly : bool with get
private override IsReadOnly : bool with get
```

<br />

#### Property Value
Type: Boolean

#### Implements
ICollection(T).IsReadOnly<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyBCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />