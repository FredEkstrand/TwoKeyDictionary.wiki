# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).BKeys Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets a collection containing the B-keys in the Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public ICollection<TKeyB> BKeys { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property BKeys As ICollection(Of TKeyB)
	Get
```

**C++**<br />
``` C++
public:
virtual property ICollection<TKeyB>^ BKeys {
	ICollection<TKeyB>^ get () sealed;
}
```

**F#**<br />
``` F#
abstract BKeys : ICollection<'TKeyB> with get
override BKeys : ICollection<'TKeyB> with get
```

<br />

#### Property Value
Type: ICollection(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>)

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />