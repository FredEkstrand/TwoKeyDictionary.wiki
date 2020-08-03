# TwoKeyValueTriple(*TKeyA*, *TKeyB*, *TValue*) Structure
 _**\[This is preliminary documentation and is subject to change.\]**_

Defines a A-key,B-key/value triple that can be set or retrieved.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct TwoKeyValueTriple<TKeyA, TKeyB, TValue>

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)
```

**C++**<br />
``` C++
[SerializableAttribute]
generic<typename TKeyA, typename TKeyB, typename TValue>
public value class TwoKeyValueTriple
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue> =  struct end
```

<br />

#### Type Parameters
&nbsp;<dl><dt>TKeyA</dt><dd>The type of the A-key.</dd><dt>TKeyB</dt><dd>The type of the B-key.</dd><dt>TValue</dt><dd>The type of the value.</dd></dl>&nbsp;
The TwoKeyValueTriple(TKeyA, TKeyB, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyValueTriple_3__ctor">TwoKeyValueTriple(TKeyA, TKeyB, TValue)</a></td><td>
Defines a A-key,B-key/value triple that can be set or retrieved.</td></tr></table>&nbsp;
<a href="#twokeyvaluetriple(*tkeya*,-*tkeyb*,-*tvalue*)-structure">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyValueTriple_3_KeyA">KeyA</a></td><td>
Gets the A-key in the A-key,B-key/value triple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyValueTriple_3_KeyB">KeyB</a></td><td>
Gets the B-key in the A-key,B-key/value triple.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyValueTriple_3_Value">Value</a></td><td>
Gets the value in the A-key,B-key/value triple.</td></tr></table>&nbsp;
<a href="#twokeyvaluetriple(*tkeya*,-*tkeyb*,-*tvalue*)-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from ValueType.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td>
Returns the hash code for this instance.
 (Inherited from ValueType.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td>
Gets the Type of the current instance.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyValueTriple_3_ToString">ToString</a></td><td>
Returns a string representation of the TwoKeyValueTriple<TKeyA, TKeyB, TValue>, using the string representations of the key and value.
 (Overrides ValueType.ToString().)</td></tr></table>&nbsp;
<a href="#twokeyvaluetriple(*tkeya*,-*tkeyb*,-*tvalue*)-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />