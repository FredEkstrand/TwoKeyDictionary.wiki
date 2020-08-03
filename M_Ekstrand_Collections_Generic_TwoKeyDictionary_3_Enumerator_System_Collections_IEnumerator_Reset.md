# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Enumerator.IEnumerator.Reset Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Sets the enumerator to its initial position, which is before the first element in the collection.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
void IEnumerator.Reset()
```

**VB**<br />
``` VB
Private Sub Reset Implements IEnumerator.Reset
```

**C++**<br />
``` C++
private:
virtual void Reset() sealed = IEnumerator::Reset
```

**F#**<br />
``` F#
private abstract Reset : unit -> unit 
private override Reset : unit -> unit 
```

<br />

#### Implements
IEnumerator.Reset()<br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td>InvalidOperationException</td><td>The collection was modified after the enumerator was created.</td></tr></table>

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator">TwoKeyDictionary(TKeyA, TKeyB, TValue).Enumerator Structure</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />