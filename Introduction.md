FastProto is a protocolized binary serialization & deserialization tool written in Java, which allows developers to 
customize binary format through annotations. It solves the problem of cross-language and cross-platform data sharing 
of Java in a new form, especially suitable for the field of Internet of Things(IoT).

## *Features*

* Binary serialization & deserialization
* Control the serialization process through annotations
* Support all Java primitive data types and their wrapper classes
* Support unsigned data types such as uint8, uint16, uint32 and uint64
* Custom endianness(big endian or little endian), datagram reverse addressing
* Support datagram compress and decompress(gzip, deflate)
* AutoType, automatically infer all Java primitive data types and their wrapper classes when using `@AutoType`
* Kafka serializer & deserializer
