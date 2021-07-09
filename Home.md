English | [中文](Home-zh.md)

The original intention of launching this project was to solve practical problems in the Internet of Things(IoT). The data 
exchange between the device and the server is an inevitable topic in the Internet of Things. According to years of project 
experience, due to many restrictions, the JSON format or ProtoBuf is not used to exchange data, but rather the original 
binary format. The embedded device packet the data according to a specific protocol, and the server parses the data according 
to the protocol. Although it is not a challenge for most engineers, but if there is a tool that can convert between binary
and Java data object, then developers can focus more on the realization of the business, why not do it.

## *What is FastProto*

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

![decode-flow](images/decode-flow.png "declode-flow")

![encode-flow](images/encode-flow.png "encode-flow-zh")
