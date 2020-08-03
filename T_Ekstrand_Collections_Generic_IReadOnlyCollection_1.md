# IReadOnlyCollection(*T*) Interface
 _**\[This is preliminary documentation and is subject to change.\]**_

Represents a strongly-typed, read-only collection of elements.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface IReadOnlyCollection<out T> : IEnumerable<T>, 
	IEnumerable

```

**VB**<br />
``` VB
Public Interface IReadOnlyCollection(Of Out T)
	Inherits IEnumerable(Of T), IEnumerable
```

**C++**<br />
``` C++
generic<typename T>
public interface class IReadOnlyCollection : IEnumerable<T>, 
	IEnumerable
```

**F#**<br />
``` F#
type IReadOnlyCollection<'T> =  
    interface
        interface IEnumerable<'T>
        interface IEnumerable
    end
```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the elements.</dd></dl>&nbsp;
The IReadOnlyCollection(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_Generic_IReadOnlyCollection_1_Count">Count</a></td><td>
Gets the number of elements in the collection.</td></tr></table>&nbsp;
<a href="#ireadonlycollection(*t*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetEnumerator</td><td>
Returns an enumerator that iterates through the collection.
 (Inherited from IEnumerable(*T*).)</td></tr></table>&nbsp;
<a href="#ireadonlycollection(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />