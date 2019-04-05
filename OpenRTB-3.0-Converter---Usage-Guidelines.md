# Getting Started

```java
Config config = new Config(); // create config object & fill in the necessary fields
OpenRtbConverter openRtbConverter = new OpenRtbConverter(config); // construct the openrtbConverter  object
try {
	BidRequest bidRequest = openRtbConverter.convert(openRtb, OpenRtb.class, BidRequest.class); // converting openRtb 3.0 object into 2.5 bidRequest object
	OpenRtb openRtb = openRtbConverter.convert(bidRequest, BidRequest.class, OpenRtb.class); // converting BidRequest 2.5 object into openRtb 3.0 object
	BidResponse bidResponse = openRtbConverter.convert(openRtb, OpenRtb.class, BidResponse.class); // converting OpenRtb 3.0 object into BidResponse 2.5 object
	OpenRtb openRtb = openRtbConverter.convert(bidResponse, BidResponse.class, OpenRtb.class); // converting BidResponse.class object to OpenRtb 3.0 object
}
catch (OpenRtbException | ConfigurationException e) {
	// do logging or failure fallback stuff
}
```

# Config

Configs are for controlling different conversion settings at request or response level. Some use cases covered include option to set the native request/response format, switching validations on or off

## Sample Config

```json
{
  "nativeRequestAsString" : true,
  "nativeResponseAsString" : true,
  "adTypeMapping" : {
  		"imp1" : "BANNER",
		"imp2" : "NATIVE"
  },
  "validate" : false,
  "disableCloning" : false
}
```

| S.no | Config Fields          | Purpose                                                                                     | Data type                                                                                      | Default value |
|------|------------------------|---------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|---------------|
| 1    | nativeRequestAsString  | put the native request as a string it will be stored as object if false.                    | boolean                                                                                        | TRUE          |
| 2    | nativeResponseAsString | put the native response as string in adm it will be stored as object if false.              | boolean                                                                                        | TRUE          |
| 3    | adTypeMapping          | Stores the mapping to impressionId to adType.                                               | AdType (enum) (following values of adType are supported - BANNER, VIDEO, NATIVE, AUDIO, AUDIT) | banner        |
| 4    | disableCloning         | It defines whether to have a deep or shallow copy of objects like Maps, Collections etc.    | boolean                                                                                        | FALSE         |
| 5    | validate               | This defines if the request needs to be validated against the constraints, specified by IAB | boolean                                                                                        | FALSE         |

## Creating Config

### Create Via setters
```java
Config config = new Config();
config.setNativeRequestAsString(true);
config.setAdTypeMapping(adTypeMapping);
```

### Create via Constructor through existing config
```java
Config oldConfig = …;
Config config = new Config(oldConfig);
```

### Create Config from Json
*** From String ***

```java
String stringContent = …;
Config config = Config.fromJson(stringContent);
Create config from input stream Json -
InputStream inpStr = …;
Config config = Config.fromJson(inpStr);
Read config object stored in JSON format from file - 
File file = …;
ClassLoader classLoader = …;
Config config = Config.fromJson(file, classLoader);
Config config = Config.fromJson(file);
Read config object stored in Json format from a reader -
Reader reader = …;
Config config = Config.fromJson(reader);
```

### Create config from YAML
*** From YAML string ***

```java
String yamlString = …;
Config config = Config.fromYaml(yamlString);
YAML inputstream -
InputStream inputStream = …;
Config config = Config.fromYaml(inputStream);
YAML from file -
File file = …;
ClassLoader classLoader = …;
Config config = Config.fromYaml(file);
Config config = Config.fromYaml(file, classLoader);
YAML from Url -
URL url = …;
Config config = Config.fromYaml(url);
YAML from reader -
Reader reader = …;
Config config = Config.fromYaml(reader);
```

## OpenRtbConverter

Driver class interfacing the library. Instantiated with config.

```java
Config config = …; //explained above
OpenRtbConverter openRtbConverter = new OpenRtbConverter(config);
```

This class is thread-safe, a single object can be used for the entire application across multiple threads.

### Convert
```java
// input and output json examples to be added for this section
```

| S.no | Parameters               | Purpose                                                                                                                                           | Is mandatory                               | Data Type                  | Example          |
|------|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|----------------------------|------------------|
| 1    | Source Class             | Source class type                                                                                                                                 | TRUE                                       | Class                      | BidRequest.class |
| 2    | Target Class             | Target class type                                                                                                                                 | TRUE                                       | Class                      | OpenRtb.class    |
| 3    | Source                   | Source class instance which needs to be converted to target class.                                                                                | TRUE                                       | Source Type                | NA               |
| 5    | Overriding config -      | Config object to override the fields of the global config object supplied at time of OpenRtbConverter object creation for this particular request | False (by default global config is picked) | Config                     | NA               |
| 6    | Overriding converter map | Overriding the converter implementation of library for some objects.                                                                              | False (by default global config is picked) | Map<Conversion, Converter> | NA               |

*** Overloaded functions ***
```java
public  <U, V> V convert(Config overridingConfig, U source, Class<U> sourceClass, Class<V> targetClass) throws ConfigurationException, OpenRtbConverterException;
public  <U, V> V convert(Config overridingConfig, U source, Class<U> sourceClass, Class<V>
targetClass, Map<Conversion, Converter> overridingMap) throws ConfigurationException,
OpenRtbConverterException;
public  <U, V> V convert(U source, Class<U> sourceClass, Class<V>
targetClass, Map<Conversion, Converter> overridingMap) throws ConfigurationException,
OpenRtbConverterException;
public <U, V> V convert(U source, Class<U> sourceClass, Class<V> targetClass) throws
 ConfigurationException, OpenRtbConverterException;
```

Converts any object from 2.5 to 3.0 or vice versa. This conversion not only covers the root level objects like converting OpenRtb.class to BidRequest.class but can also convert any internal object as well. Eg. Item.class object to Imp.class object.

### Enhance 
```java
// input and output json examples to be added for this section
```
Updates the target object with the values of the source object those values of target object which are not related to the source object won’t get touched. Enhances any object from 2.x to 3.0 or vice versa. This enhancement not only covers the root level objects like enhancing OpenRtb.class to BidRequest.class can also enhances any internal object as well. Eg. Item.class object to Imp.class object.


| S.no | Parameters               | Purpose                                                                                                                                           | Is mandatory                               | Data Type                  | Example          |
|------|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|----------------------------|------------------|
| 1    | Source Class             | source class type                                                                                                                                 | TRUE                                       | Class                      | BidRequest.class |
| 2    | Target Class             | target class type                                                                                                                                 | TRUE                                       | Class                      | OpenRtb.class    |
| 3    | Source                   | Source class instance which needs to be converted to target class.                                                                                | TRUE                                       | Source Type                | NA               |
| 4    | Target                   | Source class instance which needs to be converted to target class.                                                                                | TRUE                                       | Source Type                | NA               |
| 5    | Overriding config -      | Config object to override the fields of the global config object supplied at time of OpenRtbConverter object creation for this particular request | False (by default global config is picked) | Config                     | NA               |
| 6    | Overriding converter map | overriding the converter implementation of library for some objects.                                                                              | False (by default global config is picked) | Map<Conversion, Converter> | NA               |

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

## Overriding Config

Apart from the global config provided as the time of instantiating OpenRtbConverter object you can also provide a request scope config which overrides the provided fields for the global config. The scope of this config would only be for that particular request. This is passed as parameter in convert and enhance the functions of OpenRtbConverter.

```java
public  <U, V> V convert(Config overridingConfig, U source, Class<U> sourceClass, Class<V> targetClass) throws ConfigurationException, OpenRtbConverterException;

public  <U, V> V enhance(Config overridingConfig, U source, V target, Class<U> sourceClass, Class<V> targetClass) throws ConfigurationException, OpenRtbConverterException;
```

Eg. - 

Global config -
```json
{
  "nativeRequestAsString" : true,
  "nativeResponseAsString" : true,
  "adTypeMapping" : {
  		"imp1" : "BANNER",
		"imp2" : "NATIVE"
  },
  "validate" : false,
  "disableCloning" : false
}
```

Overriding config -
```json
{
  "nativeRequestAsString" : false,
    "validate" : true,
}
```

Effective config for this request -
```json
{
  "nativeRequestAsString" : false,
  "nativeResponseAsString" : true,
  "adTypeMapping" : {
  		"imp1" : "BANNER",
		"imp2" : "NATIVE"
  },
  "validate" : false,
  "disableCloning" : false
}
```

## Overriding Converters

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
