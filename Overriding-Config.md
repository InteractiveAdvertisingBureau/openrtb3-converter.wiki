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