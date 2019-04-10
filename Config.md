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
| 6    | openrtb2_XVersion               | OpenRtb 2_X version used during the conversion   | OpenRtbVersion (enum) (values supported are - TWO_DOT_FIVE, TWO_DOT_FOUR,
TWO_DOT_THREE)
                                                                                        | TWO_DOT_FIVE         |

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