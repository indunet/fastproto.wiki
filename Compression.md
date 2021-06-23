FastProto supports data compression. When the protocol class is decorated by the annotation EnableCompress, FastProto 
will compress the data after serialization and decompress the data before deserialization. The following compression 
algorithms are supported:

*   gzip(default)
*   deflate

```java
@EnableCompress(CompressPolicy.GZIP)
public class Weather {
    ...
}
```

