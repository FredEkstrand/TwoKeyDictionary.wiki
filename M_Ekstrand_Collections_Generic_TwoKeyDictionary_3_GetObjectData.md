# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).GetObjectData Method 
 _**\[This is preliminary documentation and is subject to change.\]**_

Implements the ISerializable interface and returns the data needed to serialize the Dictionary<TKeyA,TKeyB,TValue> instance.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
public virtual void GetObjectData(
	SerializationInfo info,
	StreamingContext context
)
```

**VB**<br />
``` VB
Public Overridable Sub GetObjectData ( 
	info As SerializationInfo,
	context As StreamingContext
)
```

**C++**<br />
``` C++
public:
virtual void GetObjectData(
	SerializationInfo^ info, 
	StreamingContext context
)
```

**F#**<br />
``` F#
abstract GetObjectData : 
        info : SerializationInfo * 
        context : StreamingContext -> unit 
override GetObjectData : 
        info : SerializationInfo * 
        context : StreamingContext -> unit 
```

<br />

#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: System.Runtime.Serialization.SerializationInfo<br />A SerializationInfo object that contains the information required to serialize the Dictionary<TKeyA,TKeyB,TValue> instance.</dd><dt>context</dt><dd>Type: System.Runtime.Serialization.StreamingContext<br />A StreamingContext structure that contains the source and destination of the serialized stream associated with the Dictionary<TKeyA,TKeyB,TValue> instance.</dd></dl>

#### Implements
ISerializable.GetObjectData(SerializationInfo, StreamingContext)<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3">TwoKeyDictionary(TKeyA, TKeyB, TValue) Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />