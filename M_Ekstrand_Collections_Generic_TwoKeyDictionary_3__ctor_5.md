# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*) Constructor (IEqualityComparer(*TKeyB*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class that is empty, has the default initial capacity, and uses the specified IEqualityComparer<TKeyB>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public TwoKeyDictionary(
	IEqualityComparer<TKeyB> comparerB
)
```

**VB**<br />
``` VB
Public Sub New ( 
	comparerB As IEqualityComparer(Of TKeyB)
)
```

**C++**<br />
``` C++
public:
TwoKeyDictionary(
	IEqualityComparer<TKeyB>^ comparerB
)
```

**F#**<br />
``` F#
new : 
        comparerB : IEqualityComparer<'TKeyB> -> TwoKeyDictionary
```

<br />

#### Parameters
&nbsp;<dl><dt>comparerB</dt><dd>Type: System.Collections.Generic.IEqualityComparer(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyB*</a>)<br />The IEqualityComparer<TKeyB> implementation to use when comparing keys, or null to use the default EqualityComparer<TKeyB> for the type of the key.</dd></dl>

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor">TwoKeyDictionary(TKeyA, TKeyB, TValue) Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />