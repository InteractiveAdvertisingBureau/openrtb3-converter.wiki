```java
Config config = new Config(); // create config object & fill in the necessary fields

OpenRtbConverter openRtbConverter = new OpenRtbConverter(config); // construct the openrtbConverter  object

try {	// converting openRtb 3.0 object into 2.5* bidRequest object
	BidRequest bidRequest = openRtbConverter.convert(openRtb, OpenRtb.class, BidRequest.class); 
	
// converting BidRequest 2.5* object into openRtb 3.0 object
	OpenRtb openRtb = openRtbConverter.convert(bidRequest, BidRequest.class, OpenRtb.class); 

	 // converting OpenRtb 3.0 object into BidResponse 2.5* object
	BidResponse bidResponse = openRtbConverter.convert(openRtb, OpenRtb.class, BidResponse.class);
	
// converting 2.5* BidResponse.class object to OpenRtb 3.0 object
	OpenRtb openRtb = openRtbConverter.convert(bidResponse, BidResponse.class, OpenRtb.class); 
}
catch (OpenRtbException | ConfigurationException e) {
	// do logging or failure fallback stuff
}

```

Note*: For conversion to/from version 2.3/2.4, please see section: h[link](https://github.com/media-net/openrtb3-converter/wiki/OpenRtb-version-2.3-2.4-support)
***
 