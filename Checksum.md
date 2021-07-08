FastProto supports data integrity verification. If the data class is annotated by the annotation CheckSum, FastProto will 
check whether the checksum matches before deserialization. If it does not match, DecodingException will be thrown.

```java
@CheckSum(value = CheckPolicy.CRC32, byteOffset = 0, length = -4, endianPolicy = EndianPolicy.BIG)
public class Weather {
    
}
```