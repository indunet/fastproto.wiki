[English](Compression.md) | 中文

FastProto支持数据压缩和解压，通过`@EnableCompress`注解启动，FastProto会在序列化之后自动压缩数据，或者在反序列化之前自动解压数据，可能抛出
`CompressException`异常。

```java
@EnableCompress(CompressPolicy.GZIP)
public class Weather {
    ...
}
```

`@EnableCompress`注解字段如下：

|  字段名称  |   类型   |   默认值  |   说明   |
|:--------:|:--------:|:--------:|:--------:|
|  value   | CompressPolicy | CompressPolicy.GZIP  |  压缩策略  |
|  level   | int            | 1                    |  压缩等级（部分算法需要）|

支持压缩算法如下：

*   gzip(default)
*   deflate
