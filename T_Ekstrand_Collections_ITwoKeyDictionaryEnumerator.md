# ITwoKeyDictionaryEnumerator Interface
 _**\[This is preliminary documentation and is subject to change.\]**_

Enumerates the elements of a nongeneric dictionary.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections">Ekstrand.Collections</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public interface ITwoKeyDictionaryEnumerator : IEnumerator
```

**VB**<br />
``` VB
Public Interface ITwoKeyDictionaryEnumerator
	Inherits IEnumerator
```

**C++**<br />
``` C++
public interface class ITwoKeyDictionaryEnumerator : IEnumerator
```

**F#**<br />
``` F#
type ITwoKeyDictionaryEnumerator =  
    interface
        interface IEnumerator
    end
```

<br />
The ITwoKeyDictionaryEnumerator type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_AKey">AKey</a></td><td>
Gets the A-key of the current dictionary entry.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_BKey">BKey</a></td><td>
Gets the B-key of the current dictionary entry.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td>Current</td><td>
Gets the current element in the collection.
 (Inherited from IEnumerator.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_Entry">Entry</a></td><td>
Gets both the A-key, B-key and the value of the current dictionary entry.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_Ekstrand_Collections_ITwoKeyDictionaryEnumerator_Value">Value</a></td><td></td></tr></table>&nbsp;
<a href="#itwokeydictionaryenumerator-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>MoveNext</td><td>
Advances the enumerator to the next element of the collection.
 (Inherited from IEnumerator.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Reset</td><td>
Sets the enumerator to its initial position, which is before the first element in the collection.
 (Inherited from IEnumerator.)</td></tr></table>&nbsp;
<a href="#itwokeydictionaryenumerator-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_Ekstrand_Collections">Ekstrand.Collections Namespace</a><br />