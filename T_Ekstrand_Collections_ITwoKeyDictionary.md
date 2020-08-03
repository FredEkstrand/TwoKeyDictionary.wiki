# ITwoKeyDictionary Interface
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents a generic collection of A-key, B-key/value triple.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections">Ekstrand.Collections</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface ITwoKeyDictionary : ICollection, 
	IEnumerable
```

**VB**<br />
``` VB
Public Interface ITwoKeyDictionary
	Inherits ICollection, IEnumerable
```

**C++**<br />
``` C++
public interface class ITwoKeyDictionary : ICollection, 
	IEnumerable
```

**F#**<br />
``` F#
type ITwoKeyDictionary =  
    interface
        interface ICollection
        interface IEnumerable
    end
```

<br />
The ITwoKeyDictionary type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionary_AKeys">AKeys</a></td><td>
Gets an ICollection<T> containing the A-keys of the ITwoKeyValueTriple<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionary_BKeys">BKeys</a></td><td>
Gets an ICollection<T> containing the B-keys of the ITwoKeyValueTriple<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Count</td><td>
Gets the number of elements contained in the ICollection.
 (Inherited from ICollection.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionary_IsFixedSize">IsFixedSize</a></td><td>
Gets a value indicating whether the ICollection<T> is fixed size.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionary_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether the ICollection<T> is read-only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>IsSynchronized</td><td>
Gets a value indicating whether access to the ICollection is synchronized (thread safe).
 (Inherited from ICollection.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionary_Item">Item</a></td><td>
Gets or sets the element with the specified key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>SyncRoot</td><td>
Gets an object that can be used to synchronize access to the ICollection.
 (Inherited from ICollection.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionary_Values">Values</a></td><td>
Gets an ICollection<T> containing the values of the ITwoKeyValueTriple<TKeyA,TKeyB,TValue>.</td></tr></table>&nbsp;
<a href="#itwokeydictionary-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_ITwoKeyDictionary_Add">Add</a></td><td>
Adds an element with the provided A-key, B-key and value to the ITwoKeyDictionary<TKeyA,TKeyB,TValue>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_ITwoKeyDictionary_Clear">Clear</a></td><td>
Removes all items from the ICollection<T>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_ITwoKeyDictionary_Contains">Contains</a></td><td>
Determines whether the ICollection<T> contains a specific A/B key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>CopyTo</td><td>
Copies the elements of the ICollection to an Array, starting at a particular Array index.
 (Inherited from ICollection.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_ITwoKeyDictionary_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through a collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Ekstrand_Collections_ITwoKeyDictionary_Remove">Remove</a></td><td>
Removes the element with the specified key from the ITwoKeyDictionary<TKeyA,TKeyB,TValue>.</td></tr></table>&nbsp;
<a href="#itwokeydictionary-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections">Ekstrand.Collections Namespace</a><br />