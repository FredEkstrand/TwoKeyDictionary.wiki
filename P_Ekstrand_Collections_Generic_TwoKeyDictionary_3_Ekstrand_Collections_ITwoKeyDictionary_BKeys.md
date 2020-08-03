# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ITwoKeyDictionary.BKeys Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets a collection containing the B-keys in the Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
ICollectionITwoKeyDictionary.BKeys { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property BKeys As ICollection
	Implements ITwoKeyDictionary.BKeys
	Get
```

**C++**<br />
``` C++
private:
virtual property ICollection^ BKeys {
	ICollection^ get () sealed = ITwoKeyDictionary::BKeys::get;
}
```

**F#**<br />
``` F#
private abstract BKeys : ICollection with get
private override BKeys : ICollection with get
```

<br />

#### Property Value
Type: ICollection

#### Implements
<a href="P_Ekstrand_Collections_ITwoKeyDictionary_BKeys">ITwoKeyDictionary.BKeys</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />