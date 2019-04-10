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