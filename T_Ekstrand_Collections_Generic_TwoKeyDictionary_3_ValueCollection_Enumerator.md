# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ValueCollection.Enumerator Structure
 _**\[This is preliminary documentation and is subject to change.\]**_

Enumerates the elements of a TwoKeyDictionary<TKeyA,TKeyB,TValue>.ValueCollection.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public struct Enumerator : IEnumerator<TValue>, 
	IDisposable, IEnumerator
```

**VB**<br />
``` VB
<SerializableAttribute>
Public Structure Enumerator
	Implements IEnumerator(Of TValue), IDisposable, IEnumerator
```

**C++**<br />
``` C++
[SerializableAttribute]
public value class Enumerator : IEnumerator<TValue>, 
	IDisposable, IEnumerator
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type Enumerator =  
    struct
        interface IEnumerator<'TValue>
        interface IDisposable
        interface IEnumerator
    end
```

<br />
The TwoKeyDictionary(TKeyA, TKeyB, TValue).ValueCollection.Enumerator type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection_Enumerator_Current">Current</a></td><td>
Gets the element at the current position of the enumerator.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).valuecollection.enumerator-structure">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection_Enumerator_Dispose">Dispose</a></td><td>
Releases all resources used by the TwoKeyDictionary<TKeyA,TKeyB,TValue>.ValueCollection.Enumerator.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from ValueType.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td>
Returns the hash code for this instance.
 (Inherited from ValueType.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td>
Gets the Type of the current instance.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection_Enumerator_MoveNext">MoveNext</a></td><td>
Advances the enumerator to the next element of the TwoKeyDictionary<TKeyA,TKeyB,TValue>.ValueCollection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td>
Returns the fully qualified type name of this instance.
 (Inherited from ValueType.)</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).valuecollection.enumerator-structure">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection_Enumerator_System_Collections_IEnumerator_Current">IEnumerator.Current</a></td><td>
Gets the element at the current position of the enumerator.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection_Enumerator_System_Collections_IEnumerator_Reset">IEnumerator.Reset</a></td><td>
Sets the enumerator to its initial position, which is before the first element in the collection.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).valuecollection.enumerator-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />