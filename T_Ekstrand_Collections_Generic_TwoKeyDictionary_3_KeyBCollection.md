# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).KeyBCollection Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents the collection of A-keys in a Dictionary<TKeyA,TKeyB,TValue>. This class cannot be inherited.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Ekstrand.Collections.Generic.TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyBCollection<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public sealed class KeyBCollection : ICollection<TKeyB>, 
	IEnumerable<TKeyB>, IEnumerable, ICollection, IReadOnlyCollection<TKeyB>
```

**VB**<br />
``` VB
<SerializableAttribute>
Public NotInheritable Class KeyBCollection
	Implements ICollection(Of TKeyB), IEnumerable(Of TKeyB), 
	IEnumerable, ICollection, IReadOnlyCollection(Of TKeyB)
```

**C++**<br />
``` C++
[SerializableAttribute]
public ref class KeyBCollection sealed : ICollection<TKeyB>, 
	IEnumerable<TKeyB>, IEnumerable, ICollection, IReadOnlyCollection<TKeyB>
```

**F#**<br />
``` F#
[<SealedAttribute>]
[<SerializableAttribute>]
type KeyBCollection =  
    class
        interface ICollection<'TKeyB>
        interface IEnumerable<'TKeyB>
        interface IEnumerable
        interface ICollection
        interface IReadOnlyCollection<'TKeyB>
    end
```

<br />
The TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyBCollection generic type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection__ctor">TwoKeyDictionary(TKeyA, TKeyB, TValue).KeyBCollection</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue>.KeyBCollection class that reflects the A-keys in the specified Dictionary<TKeyA,TKeyB,TValue></td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).keybcollection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_Count">Count</a></td><td>
Gets the number of elements contained in the Dictionary<TKeyA,TKeyB,TValue>.KeyBCollection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether the ICollection<T> is read-only.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).keybcollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_CopyTo">CopyTo</a></td><td>
Copies the Dictionary<TKeyA,TKeyB,TValue>.KeyBCollection elements to an existing one-dimensional Array, starting at the specified array index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td>
Determines whether the specified Object is equal to the current Object.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the Dictionary<TKeyA,TKeyB,TValue>.KeyBCollection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td>
Serves as a hash function for a particular type.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td>
Gets the Type of the current instance.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td>
Returns a string that represents the current object.
 (Inherited from Object.)</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).keybcollection-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_Generic_ICollection{TKeyB}_Add">ICollection(TKeyB).Add</a></td><td>
Adds an item to the ICollection<T>. This implementation always throws NotSupportedException.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_Generic_ICollection{TKeyB}_Clear">ICollection(TKeyB).Clear</a></td><td>
Removes all items from the ICollection<T>. This implementation always throws NotSupportedException.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_Generic_ICollection{TKeyB}_Contains">ICollection(TKeyB).Contains</a></td><td>
Determines whether the ICollection<T> contains a specific value.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_ICollection_CopyTo">ICollection.CopyTo</a></td><td>
Copies the elements of the ICollection to an Array, starting at a particular Array index.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_Generic_IEnumerable{TKeyB}_GetEnumerator">IEnumerable(TKeyB).GetEnumerator</a></td><td>
Returns an enumerator that iterates through a collection.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td>
Returns an enumerator that iterates through a collection.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_Generic_ICollection{TKeyB}_IsReadOnly">ICollection(TKeyB).IsReadOnly</a></td><td>
Gets a value indicating whether the ICollection<T> is read-only.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_ICollection_IsSynchronized">ICollection.IsSynchronized</a></td><td>
Gets a value indicating whether access to the ICollection is synchronized (thread safe).</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_Generic_ICollection{TKeyB}_Remove">ICollection(TKeyB).Remove</a></td><td>
Removes the first occurrence of a specific object from the ICollection<T>. This implementation always throws NotSupportedException.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_KeyBCollection_System_Collections_ICollection_SyncRoot">ICollection.SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the ICollection.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*).keybcollection-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />