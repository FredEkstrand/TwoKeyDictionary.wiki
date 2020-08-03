# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).OnDeserialization Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Implements the ISerializable interface and raises the deserialization event when the deserialization is complete.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public void OnDeserialization(
	Object sender
)
```

**VB**<br />
``` VB
Public Sub OnDeserialization ( 
	sender As Object
)
```

**C++**<br />
``` C++
public:
virtual void OnDeserialization(
	Object^ sender
) sealed
```

**F#**<br />
``` F#
abstract OnDeserialization : 
        sender : Object -> unit 
override OnDeserialization : 
        sender : Object -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>sender</dt><dd>Type: System.Object<br />The source of the deserialization event.</dd></dl>

#### Implements
IDeserializationCallback.OnDeserialization(Object)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />