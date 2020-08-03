# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ITwoKeyDictionary.Values Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets a collection containing the values in the Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
ICollectionITwoKeyDictionary.Values { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property Values As ICollection
	Implements ITwoKeyDictionary.Values
	Get
```

**C++**<br />
``` C++
private:
virtual property ICollection^ Values {
	ICollection^ get () sealed = ITwoKeyDictionary::Values::get;
}
```

**F#**<br />
``` F#
private abstract Values : ICollection with get
private override Values : ICollection with get
```

<br />

#### Property Value
Type: ICollection

#### Implements
<a href="P_Ekstrand_Collections_ITwoKeyDictionary_Values">ITwoKeyDictionary.Values</a><br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />