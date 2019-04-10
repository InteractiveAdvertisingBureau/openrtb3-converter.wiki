Updates the target object with the values of the source object those values of target object which are not related to the source object won’t get touched. Enhances any object from 2.x to 3.0 or vice versa. This enhancement not only covers the root level objects like enhancing OpenRtb.class to BidRequest.class can also enhances any internal object as well. Eg. Item.class object to Imp.class object.

*** Overloaded functions ***
```java
public  <U, V> V enhance(Config overridingConfig, U source, V target, Class<U> sourceClass, Class<V> targetClass) throws ConfigurationException, OpenRtbConverterException;
public  <U, V> V enhance(Config overridingConfig, U source, V target, Class<U> sourceClass, Class<V>
targetClass, Map<Conversion, Converter> overridingMap) throws ConfigurationException,
OpenRtbConverterException;
public  <U, V> V enhance(U source, V target, Class<U> sourceClass, Class<V>
targetClass, Map<Conversion, Converter> overridingMap) throws ConfigurationException,
OpenRtbConverterException;
public <U, V> V enhance(U source, V target, Class<U> sourceClass, Class<V> targetClass) throws
 ConfigurationException, OpenRtbConverterException;
```
