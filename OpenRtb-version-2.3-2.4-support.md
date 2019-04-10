For Ortb 2.4 or 2.3 conversions, the user can pass TWO_DOT_FOUR or TWO_DOT_THREE respectively in the openRtbVersion2_XVersion field of overriding configs. In case the user does not provide any openrtb version, the default configs along with overriding converters, if any provided for the request or response, are used.
 

Example of overriding config for 2.4 conversion 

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
Using global config the converter will convert from 2.5 to 3.0 and vice-versa

The overriding config will be - 
```json
{
  "openRtbVersion2_XVersion": "TWO_DOT_FOUR"
}
```
By using overriding config converter will convert from 3.0 to 2.4 and vice-versa
