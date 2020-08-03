# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*) Constructor (IEqualityComparer(*TKeyA*))
 _**\[This is preliminary documentation and is subject to change.\]**_

Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class that is empty, has the default initial capacity, and uses the specified IEqualityComparer<TKeyA>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public TwoKeyDictionary(
	IEqualityComparer<TKeyA> comparerA
)
```

**VB**<br />
``` VB
Public Sub New ( 
	comparerA As IEqualityComparer(Of TKeyA)
)
```

**C++**<br />
``` C++
public:
TwoKeyDictionary(
	IEqualityComparer<TKeyA>^ comparerA
)
```

**F#**<br />
``` F#
new : 
        comparerA : IEqualityComparer<'TKeyA> -> TwoKeyDictionary
```

<br />

#### Parameters
&nbsp;<dl><dt>comparerA</dt><dd>Type: System.Collections.Generic.IEqualityComparer(<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">*TKeyA*</a>)<br />The IEqualityComparer<TKeyA> implementation to use when comparing keys, or null to use the default IEqualityComparer<TKeyA> for the type of the key.</dd></dl>

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="Overload_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor">TwoKeyDictionary(TKeyA, TKeyB, TValue) Overload</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />