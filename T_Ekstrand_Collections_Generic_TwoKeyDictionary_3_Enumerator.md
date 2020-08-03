# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).Enumerator Structure
 _**\[This is preliminary documentation and is subject to change.\]**_

Enumerates the elements of a Dictionary<TKeyA,TKeyB,TValue>.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Enumerator : IEnumerator<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>, 
	IDisposable, IEnumerator, ITwoKeyDictionaryEnumerator
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Enumerator
	Implements IEnumerator(Of TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)), 
	IDisposable, IEnumerator, ITwoKeyDictionaryEnumerator
```

**C++**<br />
``` C++
[SerializableAttribute]
public value class Enumerator : IEnumerator<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>, 
	IDisposable, IEnumerator, ITwoKeyDictionaryEnumerator
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type Enumerator =  
    struct
        interface IEnumerator<TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue>>
        interface IDisposable
        interface IEnumerator
        interface ITwoKeyDictionaryEnumerator
    end
```

<br />
The TwoKeyDictionary(TKeyA, TKeyB, TValue).Enumerator generic type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_Current">Current</a></td><td>
The element in the Dictionary<TKeyA,TKeyB,TValue> at the current position of the enumerator.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).enumerator-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_Dispose">Dispose</a></td><td>
Releases all resources used by the TwoKeyDictionary<TKeyA,TKeyB,TValue>.Enumerator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from ValueType.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td>
Returns the hash code for this instance.
 (Inherited from ValueType.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td>
Gets the Type of the current instance.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_MoveNext">MoveNext</a></td><td>
Advances the enumerator to the next element of the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td>
Returns the fully qualified type name of this instance.
 (Inherited from ValueType.)</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).enumerator-structure">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_System_Collections_IEnumerator_Current">IEnumerator.Current</a></td><td>
The element in the collection at the current position of the enumerator, as an Object.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_System_Collections_IEnumerator_Reset">IEnumerator.Reset</a></td><td>
Sets the enumerator to its initial position, which is before the first element in the collection.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_AKey">ITwoKeyDictionaryEnumerator.AKey</a></td><td>
Gets the A-key of the element at the current position of the enumerator.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_BKey">ITwoKeyDictionaryEnumerator.BKey</a></td><td>
Gets the B-key of the element at the current position of the enumerator.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_Entry">ITwoKeyDictionaryEnumerator.Entry</a></td><td>
The element in the dictionary at the current position of the enumerator, as a DictionaryEntry.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Enumerator_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_Value">ITwoKeyDictionaryEnumerator.Value</a></td><td>
Gets the value of the element at the current position of the enumerator.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).enumerator-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />