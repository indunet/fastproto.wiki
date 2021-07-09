FastProto supports multiple data types, in addition to Java primitive data types and their wrapper classes, FastProto 
also supports Timestamp, String and byte array, all above type annotations can be replaced by `@AutoType`. Taking into 
account cross-language data sharing, unsigned types, int8, int16 are also introduced.

| Annotation      | Java               | C/C++          | Size        |   AutoType |
|:---------------:|:------------------:|:--------------:|:-----------:|:-----------:|
| `@BooleanType`    | Boolean / boolean  | bool           | 1 bit       |  √ |    
| `@CharacterType`  | Character / char   | --             | 2 bytes     |  √  |    
| `@ByteType`       | Byte / byte        | char           | 1 byte      |  √  |    
| `@ShortType`      | Short / short      | short          | 2 bytes     |  √  |    
| `@IntegerType`    | Integer / int      | int            | 4 bytes     |  √ |    
| `@LongType`       | Long / long        | long long      | 8 bytes     |  √ |    
| `@FloatType`      | Float / float      | float          | 4 bytes     |  √  |    
| `@DoubleType`     | Double / double    | double         | 8 bytes     |  √ |    
| `@Integer8Type`   | Integer / int      | char           | 1 byte      |  ×  |    
| `@Integer16Type`  | Integer / int      | short          | 2 bytes     |  × |    
| `@UInteger8Type`  | Integer / int      | unsigned char  | 1 byte      |  ×  |    
| `@UInteger16Type` | Integer / int      | unsigned short | 2 bytes     |  × |    
| `@UInteger32Type` | Long / long        | unsigned long  | 4 bytes     |  × |    
| `@UInteger64Type` | BigInteger        | unsigned long long | 8 bytes  |  √ |    
| `@BinaryType`     | byte[]             | char[]         | N bytes     |  √  |    
| `@StringType`     | java.lang.String   | --             | N bytes     |  √ |    
| `@TimestampType`  | java.sql.Timestamp | --             | 4 / 8 bytes |  √  |    

## What is AutoType

When the data type of the protocol is Java's native data type, developers can directly use the AutoType annotation to 
annotate, and FastProto can infer the protocol type based on the field type.

## Reverse Addressing

In order to resolve indefinite length data, FastProto supports reverse addressing:

*   If the byte offset is equal to -1, then address to the end of the message. Similarly, if the byte offset is equal 
    to -2, then the second-to-last byte of the data is addressed
*   The length of StringType and BianryType also supports reverse addressing. If the length is equal to -1, then the 
    address is to the end of the message. Similarly, if the length is equal to -2, then the second-to-last byte of the 
    data is addressed