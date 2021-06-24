FastProto supports protocol version verification to prevent developers from using unmatched data to deserialize and 
get wrong results. If the data class is annotated by ProtocolVersion, FastProto will check whether the protocol version 
matches before deserialization. If the version does not match, EncodeException will be thrown. FastProto will encode the 
version during serialization.

```java
@ProtocolVersion(value = 78, version = 17)
public class Weather {
    ...
}
```