Converter Interface - This interface is where the actual mappings happen. The target objects are created in the map function and all the mappings from source to target are performed in the enhance function.
The OpenRtb 2.4 and 2.3 mappings are provided out of the box by the library using overriding converter feature of the library.
For Ortb 2.4 or 2.3 conversions, the user can pass TWO_DOT_FOUR or TWO_DOT_THREE respectively in the openRtbVersion2_XVersion field of overriding configs. In case the user does not provide any openrtb version, the default configs along with overriding converters, if any provided for the request or response, are used.

```java
public interface Converter<U, V> {

 V map(U source, Config config, Provider<Conversion, Converter> converterProvider) throws
   OpenRtbConverterException;

 void enhance(U source, V target, Config config, Provider<Conversion, Converter>
   converterProvider) throws OpenRtbConverterException;
}
```

Library allows you to create your own converter implementations for a particular conversion from class A to class B in case an overriding converter is provided in the convert or enhance functions of openRtbConverter then that overrides the default converter provided by the library for that conversion. The scope of overriding converter is limited to that particular request.

Example Overriding Converter-

Suppose we want to override the conversion of A.class object to B.class  object 

Suppose Existing implementation is - 

```java
public class AToBConverter implements Converter<A, B> {

 @Override
 public net.media.openrtb3.Bid map(A source, Config config)throws OpenRtbConverterException {
   if (isNull(source)) {
     return null;
   }
   B b = new B();
   enhance(source, b, config);
   return b;
 }

 @Override
 public void enhance(A source, B target, Config config) throws OpenRtbConverterException{
   if (source == null || target == null) {
     return;
   }
   target.setB1(source.getA1);
   target.setB2(source.getA2);
 }
}
```

suppose in our new implementation b2 field of B is set from a3 field of A, so new implementation becomes -

```java
public class NewAToBConverter implements Converter<A, B> {

 @Override
 public net.media.openrtb3.Bid map(A source, Config config)throws OpenRtbConverterException {
   if (isNull(source)) {
     return null;
   }
   B b = new B();
   enhance(source, b, config);
   return b;
 }

 @Override
 public void enhance(A source, B target, Config config) throws OpenRtbConverterException{
   if (source == null || target == null) {
     return;
   }
   target.setB1(source.getA1);
   target.setB2(source.getA3);
 }
}
```

To make this converter effective we need to supply it in an overriding map to the conversion or enhance function.

```java
Map<Conversion, Converter> overridingConverters = new HashMap<>();
overridingConverters.put(new Conversion(A.class, B.class), new NewAToBConverter());
OpenRtbConverter openRtbConverter = …;
openRtbConverter.convert(source, sourceClass, targetClass, overridingConverters);
```