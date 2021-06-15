| Byte Offset | Bit Offset | Data Type(C/C++)   | Signal Name       | Unit |  Formula  |
|:-----------:|:----------:|:--------------:|:-----------------:|:----:|:---------:|
| 14-17       |            | unsigned int   | pressure          |  Pa  | p * 0.1   |

Perhaps you have noticed that the pressure signal in the protocol table corresponds to a conversion formula, which 
needs to be multiplied by 0.1, that is very common in IoT communications. In order to help developers reduce intermediate 
steps, FastProto supports specifing decoding formulas and encoding formulas.

First define a decoding conversion formula, which must implement the `java.lang.function.Function`.

```java
public class PressureDecodeFormula implements Function<Long, Double> {
    @Override
    public Double apply(Long value) {
        return value * 0.1;
    }
}
```

Modify the annotation and data type of the pressure field.

```
@UInteger32Type(value = 14, afterDecode = DecodeSpeedFormula.class)
double pressure;
```

An encoding formula is needed if serialize the object, which also need to 
implement the `java.lang.function.Function`.

```java
public class PressureEncodeFormula implements Function<Double, Long> {
    @Override
    public Long apply(Double value) {
        return (int) (value * 10);
    }
}
```

Modify the annotation of the pressure field.

```
@UInteger32Type(value = 14, afterDecode = PressureDecodeFormula.class, beforeEncode = PressureEncodeFormula.class)
double pressure;
```
