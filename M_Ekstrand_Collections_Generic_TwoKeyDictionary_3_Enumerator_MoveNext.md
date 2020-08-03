# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Enumerator.MoveNext Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Advances the enumerator to the next element of the Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public bool MoveNext()
```

**VB**<br />
``` VB
Public Function MoveNext As Boolean
```

**C++**<br />
``` C++
public:
virtual bool MoveNext() sealed
```

**F#**<br />
``` F#
abstract MoveNext : unit -> bool 
override MoveNext : unit -> bool 
```

<br />

#### Return Value
Type: Boolean<br />true if the enumerator was successfully advanced to the next element; false if the enumerator has passed the end of the collection.

#### Implements
IEnumerator.MoveNext()<br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>InvalidOperationException</td><td>The collection was modified after the enumerator was created.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator">TwoKeyDictionary(TKeyA, TKeyB, TValue).Enumerator Structure</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />