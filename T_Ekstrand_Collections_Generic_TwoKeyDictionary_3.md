# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*) Class
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents a collection of A-keys, B-Keys and values.


## Inheritance Hierarchy
System.Object<br />&nbsp;&nbsp;Ekstrand.Collections.Generic.TwoKeyDictionary(TKeyA, TKeyB, TValue)<br />
**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
[SerializableAttribute]
public class TwoKeyDictionary<TKeyA, TKeyB, TValue> : ICollection<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>, 
	IEnumerable<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>, IEnumerable, ITwoKeyDictionary, 
	ICollection, IReadOnlyCollection<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>, ISerializable, 
	IDeserializationCallback

```

**VB**<br />
``` VB
<SerializableAttribute>
Public Class TwoKeyDictionary(Of TKeyA, TKeyB, TValue)
	Implements ICollection(Of TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)), 
	IEnumerable(Of TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)), IEnumerable, 
	ITwoKeyDictionary, ICollection, IReadOnlyCollection(Of TwoKeyValueTriple(Of TKeyA, TKeyB, TValue)), 
	ISerializable, IDeserializationCallback
```

**C++**<br />
``` C++
[SerializableAttribute]
generic<typename TKeyA, typename TKeyB, typename TValue>
public ref class TwoKeyDictionary : ICollection<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>, 
	IEnumerable<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>, IEnumerable, ITwoKeyDictionary, 
	ICollection, IReadOnlyCollection<TwoKeyValueTriple<TKeyA, TKeyB, TValue>>, ISerializable, 
	IDeserializationCallback
```

**F#**<br />
``` F#
[<SerializableAttribute>]
type TwoKeyDictionary<'TKeyA, 'TKeyB, 'TValue> =  
    class
        interface ICollection<TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue>>
        interface IEnumerable<TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue>>
        interface IEnumerable
        interface ITwoKeyDictionary
        interface ICollection
        interface IReadOnlyCollection<TwoKeyValueTriple<'TKeyA, 'TKeyB, 'TValue>>
        interface ISerializable
        interface IDeserializationCallback
    end
```

<br />

#### Type Parameters
&nbsp;<dl><dt>TKeyA</dt><dd>The type of the A-keys in the dictionary.</dd><dt>TKeyB</dt><dd>The type of the B-keys in the dictionary.</dd><dt>TValue</dt><dd>The type of the values in the dictionary.</dd></dl>&nbsp;
The TwoKeyDictionary(TKeyA, TKeyB, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor">TwoKeyDictionary(TKeyA, TKeyB, TValue)()</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class that is empty, has the default initial capacity, and uses the default equality comparer for the key type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor_3">TwoKeyDictionary(TKeyA, TKeyB, TValue)(IEqualityComparer(TKeyA))</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class that is empty, has the default initial capacity, and uses the specified IEqualityComparer<TKeyA>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor_5">TwoKeyDictionary(TKeyA, TKeyB, TValue)(IEqualityComparer(TKeyB))</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class that is empty, has the default initial capacity, and uses the specified IEqualityComparer<TKeyB>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor_6">TwoKeyDictionary(TKeyA, TKeyB, TValue)(Int32)</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class that is empty, has the specified initial capacity, and uses the default equality comparer for the key type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor_1">TwoKeyDictionary(TKeyA, TKeyB, TValue)(TwoKeyDictionary(TKeyA, TKeyB, TValue))</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> and uses the default equality comparer for the key type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor_4">TwoKeyDictionary(TKeyA, TKeyB, TValue)(IEqualityComparer(TKeyA), IEqualityComparer(TKeyB))</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class that is empty, has the default initial capacity, and uses the specified IEqualityComparer<TKeyA> and IEqualityComparer<TKeyB>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor_8">TwoKeyDictionary(TKeyA, TKeyB, TValue)(SerializationInfo, StreamingContext)</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class with serialized data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor_7">TwoKeyDictionary(TKeyA, TKeyB, TValue)(Int32, IEqualityComparer(TKeyA), IEqualityComparer(TKeyB))</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> class that is empty, has the specified initial capacity, and uses the specified IEqualityComparer<TKeyA> and IEqualityComparer<TKeyB>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3__ctor_2">TwoKeyDictionary(TKeyA, TKeyB, TValue)(TwoKeyDictionary(TKeyA, TKeyB, TValue), IEqualityComparer(TKeyA), IEqualityComparer(TKeyB))</a></td><td>
Initializes a new instance of the Dictionary<TKeyA,TKeyB,TValue> and uses the IEqualityComparer<TKeyA> and IEqualityComparer<TKeyB>.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_AKeys">AKeys</a></td><td>
Gets a collection containing the A-keys in the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_BKeys">BKeys</a></td><td>
Gets a collection containing the B-keys in the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Count">Count</a></td><td>
Gets the number of A-key/B-Key/value triple contained in the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_IsFixedSize">IsFixedSize</a></td><td>
Gets a value that indicates whether the IDictionary has a fixed size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_IsReadOnly">IsReadOnly</a></td><td>
Gets a value that indicates whether the dictionary is read-only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_IsSynchronized">IsSynchronized</a></td><td>
Gets a value that indicates whether access to the ICollection is synchronized(thread safe).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Item">Item(Object)</a></td><td>
Gets or sets the value with the specified key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Item_1">Item(TKeyA)</a></td><td>
Gets or sets the value associated with the specified A-key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Item_2">Item(TKeyB)</a></td><td>
Gets or sets the value associated with the specified B-key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_SyncRoot">SyncRoot</a></td><td>
Gets an object that can be used to synchronize access to the ICollection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Values">Values</a></td><td>
Gets a collection containing the values in the Dictionary<TKeyA,TKeyB,TValue>.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Add">Add(TwoKeyValueTriple(TKeyA, TKeyB, TValue))</a></td><td>
Adds the specified value to the ICollection<T> with the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Add_1">Add(Object, Object, Object)</a></td><td>
Adds the specified key and value to the dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Add_2">Add(TKeyA, TKeyB, TValue)</a></td><td>
Adds the specified key and value to the dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Clear">Clear</a></td><td>
Removes all keys and values from the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Contains_1">Contains(Object)</a></td><td>
The key to locate in the IDictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Contains">Contains(TwoKeyValueTriple(TKeyA, TKeyB, TValue))</a></td><td>
Determines whether the ICollection<T> contains a specific key and value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ContainsKeyA">ContainsKeyA</a></td><td>
Determines whether the Dictionary<TKeyA,TKeyB,TValue> contains the specified A-key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ContainsKeyB">ContainsKeyB</a></td><td>
Determines whether the Dictionary<TKeyA,TKeyB,TValue> contains the specified B-key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ContainsValue">ContainsValue</a></td><td>
Determines whether the Dictionary<TKeyA,TKeyB,TValue> contains a specific value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_CopyTo_1">CopyTo(Array, Int32)</a></td><td>
Copies the elements of the ICollection<T> to an array, starting at the specified array index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_CopyTo">CopyTo(TwoKeyValueTriple(TKeyA, TKeyB, TValue)[], Int32)</a></td><td>
Copies the elements of the ICollection<T> to an array of type TwoKeyValueTriple<TKeyA,TKeyB,TValue>, starting at the specified array index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Equals</td><td>
Determines whether the specified Object is equal to the current Object.
 (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>Finalize</td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetHashCode</td><td>
Serves as a hash function for a particular type.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_GetObjectData">GetObjectData</a></td><td>
Implements the ISerializable interface and returns the data needed to serialize the Dictionary<TKeyA,TKeyB,TValue> instance.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetType</td><td>
Gets the Type of the current instance.
 (Inherited from Object.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td>MemberwiseClone</td><td>
Creates a shallow copy of the current Object.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_OnDeserialization">OnDeserialization</a></td><td>
Implements the ISerializable interface and raises the deserialization event when the deserialization is complete.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Remove_1">Remove(Object)</a></td><td>
Removes the element with the specified key from the IDictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Remove_2">Remove(TKeyA)</a></td><td>
Removes the value with the specified A-key from the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Remove_3">Remove(TKeyB)</a></td><td>
Removes the value with the specified B-key from the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Remove">Remove(TwoKeyValueTriple(TKeyA, TKeyB, TValue))</a></td><td>
Removes a A-key, B-key and value from the dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_RemoveKeyA">RemoveKeyA</a></td><td>
Removes the value with the specified A-key from the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_RemoveKeyB">RemoveKeyB</a></td><td>
Removes the value with the specified B-key from the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>ToString</td><td>
Returns a string that represents the current object.
 (Inherited from Object.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_TryGetValueKeyA">TryGetValueKeyA</a></td><td>
Gets the value associated with the specified A-key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_TryGetValueKeyB">TryGetValueKeyB</a></td><td>
Gets the value associated with the specified B-key.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*)-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td>
Returns an enumerator that iterates through the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Ekstrand_Collections_ITwoKeyDictionary_AKeys">ITwoKeyDictionary.AKeys</a></td><td>
Gets a collection containing the A-keys in the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Ekstrand_Collections_ITwoKeyDictionary_BKeys">ITwoKeyDictionary.BKeys</a></td><td>
Gets a collection containing the B-keys in the Dictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Ekstrand_Collections_ITwoKeyDictionary_GetEnumerator">ITwoKeyDictionary.GetEnumerator</a></td><td>
Returns an IDictionaryEnumerator for the IDictionary.</td></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private property](media/privproperty.gif "Private property")</td><td><a href="P_Ekstrand_Collections_Generic_TwoKeyDictionary_3_Ekstrand_Collections_ITwoKeyDictionary_Values">ITwoKeyDictionary.Values</a></td><td>
Gets a collection containing the values in the Dictionary<TKeyA,TKeyB,TValue>.</td></tr></table>&nbsp;
<a href="#twokeydictionary(*tkeya*,-*tkeyb*,-*tvalue*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />