# TwoKeyDictionary(*TKeyA*, *TKeyB*, *TValue*).ValueCollection.ICollection.SyncRoot Property 
 _**\[This is preliminary documentation and is subject to change.\]**_

Gets an object that can be used to synchronize access to the ICollection.

**Namespace:**&nbsp;<a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic</a><br />**Assembly:**&nbsp;TwoKeyDictionary (in TwoKeyDictionary.dll) Version: 1.0.0.0 (1.0.0.0)

## Syntax

**C#**<br />
``` C#
ObjectICollection.SyncRoot { get; }
```

**VB**<br />
``` VB
Private ReadOnly Property SyncRoot As Object
	Implements ICollection.SyncRoot
	Get
```

**C++**<br />
``` C++
private:
virtual property Object^ SyncRoot {
	Object^ get () sealed = ICollection::SyncRoot::get;
}
```

**F#**<br />
``` F#
private abstract SyncRoot : Object with get
private override SyncRoot : Object with get
```

<br />

#### Property Value
Type: Object

#### Implements
ICollection.SyncRoot<br />

## See Also


#### Reference
<a href="T_Ekstrand_Collections_Generic_TwoKeyDictionary_3_ValueCollection">TwoKeyDictionary(TKeyA, TKeyB, TValue).ValueCollection Class</a><br /><a href="N_Ekstrand_Collections_Generic">Ekstrand.Collections.Generic Namespace</a><br />