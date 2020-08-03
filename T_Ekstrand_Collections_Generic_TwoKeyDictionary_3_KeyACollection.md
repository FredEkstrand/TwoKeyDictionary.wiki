# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyACollection Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents the collection of A-keys in a Dictionary<TKeyA,TKeyB,TValue>. This class cannot be inherited.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Ekstrand.Collections.Generic.TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyACollection<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class KeyACollection : ICollection<TKeyA>, 
	IEnumerable<TKeyA>, IEnumerable, ICollection, IReadOnlyCollection<TKeyA>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public NotInheritable Class KeyACollection
	Implements ICollection(Of TKeyA), IEnumerable(Of TKeyA), 
	IEnumerable, ICollection, IReadOnlyCollection(Of TKeyA)
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class KeyACollection sealed : ICollection<TKeyA>, 
	IEnumerable<TKeyA>, IEnumerable, ICollection, IReadOnlyCollection<TKeyA>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type KeyACollection =  
    class
        interface ICollection<'TKeyA>
        interface IEnumerable<'TKeyA>
        interface IEnumerable
        interface ICollection
        interface IReadOnlyCollection<'TKeyA>
    end
```

<br />
The TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyACollection generic type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection__ctor">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyACollection</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue>.KeyACollection class that reflects the A-keys in the specified Dictionary<TKeyA,TKeyB,TValue>.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).keyacollection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_Count">Count</a></td><td>
Gets the number of elements contained in the Dictionary<TKeyA,TKeyB,TValue>.KeyACollection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether the ICollection<T> is read-only.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).keyacollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_CopyTo">CopyTo</a></td><td>
Copies the Dictionary<TKeyA,TKeyB,TValue>.KeyACollection elements to an existing one-dimensional Array, starting at the specified array index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td>
Determines whether the specified Object is equal to the current Object.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the Dictionary<TKeyA,TKeyB,TValue>.KeyACollection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td>
Serves as a hash function for a particular type.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td>
Gets the Type of the current instance.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td>
Returns a string that represents the current object.
 (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).keyacollection-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_Generic_ICollection{TKeyA}_Add">ICollection(TKeyA).Add</a></td><td>
Adds an item to the ICollection<T>. This implementation always throws NotSupportedException.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_Generic_ICollection{TKeyA}_Clear">ICollection(TKeyA).Clear</a></td><td>
Removes all items from the ICollection<T>. This implementation always throws NotSupportedException.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_Generic_ICollection{TKeyA}_Contains">ICollection(TKeyA).Contains</a></td><td>
Determines whether the ICollection<T> contains a specific value.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_ICollection_CopyTo">ICollection.CopyTo</a></td><td>
Copies the elements of the ICollection to an Array, starting at a particular Array index.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_Generic_IEnumerable{TKeyA}_GetEnumerator">IEnumerable(TKeyA).GetEnumerator</a></td><td>
Returns an enumerator that iterates through a collection.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td>
Returns an enumerator that iterates through a collection.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_Generic_ICollection{TKeyA}_IsReadOnly">ICollection(TKeyA).IsReadOnly</a></td><td>
Gets a value indicating whether the ICollection<T> is read-only.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_ICollection_IsSynchronized">ICollection.IsSynchronized</a></td><td>
Gets a value indicating whether access to the ICollection is synchronized (thread safe).</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_Generic_ICollection{TKeyA}_Remove">ICollection(TKeyA).Remove</a></td><td>
Removes the first occurrence of a specific object from the ICollection<T>. This implementation always throws NotSupportedException.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyACollection_System_Collections_ICollection_SyncRoot">ICollection.SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the ICollection.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).keyacollection-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />