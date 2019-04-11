## Getting Started

The below snippet shows how to get started with using the library.

```java
Config config = new Config(); // create config object & fill in the necessary fields

OpenRtbConverter openRtbConverter = new OpenRtbConverter(config); // construct the openrtbConverter  object

try {	
// converting openrtb wrapper containing openRtb 3.0 object into 2.5* bidRequest object
	BidRequest2_X bidRequest = openRtbConverter.convert(openRtbWrapper, OpenRTBWrapper3_X.class, BidRequest2_X.class); 
	
// converting BidRequest 2.5* object into openRtb wrapper containing openRtb 3.0 object
	OpenRTBWrapper3_X openRtbWrapper = openRtbConverter.convert(bidRequest, BidRequest2_X.class, OpenRTBWrapper3_X.class); 

// converting stringified json form of BidRequest 2.5* object into openRtb wrapper containing openRtb 3.0 object
	String openRtbWrapper = openRtbConverter.convert(bidRequestString, BidRequest2_X.class, OpenRTBWrapper3_X.class); 

// converting openrtb wrapper containing OpenRtb 3.0 object into BidResponse 2.5* object
	BidResponse2_X bidResponse = openRtbConverter.convert(openRtb, OpenRTBWrapper3_X.class, BidResponse2_X.class);
	
// converting 2.5* BidResponse.class object to ipenrtb wrapper containing OpenRtb 3.0 object
	OpenRTBWrapper3_X openRtb = openRtbConverter.convert(bidResponse, BidResponse2_X.class, OpenRTBWrapper3_X.class); 
}
catch (OpenRtbException e) {
	// do logging or failure fallback stuff
}

```

Note*: For conversion to/from version 2.3/2.4, please see section: [link](https://github.com/media-net/openrtb3-converter/wiki/OpenRtb-version-2.3-2.4-support)
***

#### Sample Request Conversions -

<details><summary> Request 3.0 Json</summary>
```
{
  "openrtb": {
    "ver": "3.0",
    "domainSpec": "adcom",
    "domainVer": "1.0",
    "request": {
      "id": "80ce30c53c16e6ede735f123ef6e32361bfc7b22",
      "test": 1,
      "tmax": 100,
      "at": 1,
      "cur": [
        "USD"
      ],
      "seat": [
        "a"
      ],
      "wseat": 1,
      "cdata": "ewew",
      "source": {
        "tid": "dd",
        "ts": 1,
        "ds": "ds",
        "dsmap": "abcdefghij",
        "cert": "abc.com/xyz/efg",
        "digest": "digest:digest, abcde:efg",
        "pchain": "dd",
        "ext": {
          "dummy": "ff",
          "fd": 1
        }
      },
      "item": [
        {
          "id": "1",
          "qty": 1,
          "seq": 1,
          "flr": 0.03,
          "flrcur": "USD",
          "exp": 1,
          "dt": 1,
          "dlvy": 1,
          "metric": [
            {
              "type": "dd",
              "value": 1.0,
              "vendor": "dssf",
              "ext": {
                "dummy": "ff"
              }
            }
          ],
          "deal": [
            {
              "id": "ww",
              "flr": 0.0,
              "flrcur": "USD",
              "at": 1,
              "wseat": [
                "dd",
                "as"
              ],
              "wadomain": [
                "ss.com",
                "abc.com"
              ],
              "ext": {
                "dummy": "ff"
              }
            }
          ],
          "spec": {
            "placement": {
              "tagid": "re",
              "ssai": 1,
              "sdk": "dd",
              "sdkver": "22",
              "reward": 1,
              "wlang": [
                "en"
              ],
              "secure": 1,
              "admx": 1,
              "curlx": 0,
              "display": {
                "pos": 0,
                "instl": 0,
                "topframe": 22,
                "ifrbust": [
                  "abc",
                  "def"
                ],
                "clktype": 1,
                "ampren": 1,
                "ptype": 1,
                "context": 2,
                "mime": [
                  "application/x-shockwave-flash",
                  "image/jpg"
                ],
                "api": [
                  3,
                  2
                ],
                "ctype": [
                  1
                ],
                "w": 300,
                "h": 250,
                "unit": 1,
                "priv": 0,
                "displayfmt": [
                  {
                    "w": 200,
                    "h": 20,
                    "wratio": 200,
                    "hratio": 30,
                    "expdir": [
                      3,
                      9
                    ],
                    "ext": {
                      "dummy": "ffaa",
                      "wmin": 3
                    }
                  },
                  {
                    "w": 33,
                    "h": 11,
                    "wratio": 200,
                    "hratio": 30,
                    "expdir": [
                      3,
                      9
                    ],
                    "ext": {
                      "dummy": "ffaa",
                      "wmin": 3
                    }
                  }
                ],
                "event": [
                  {
                    "type": 1,
                    "method": [
                      1
                    ],
                    "api": [
                      1,
                      2
                    ],
                    "jstrk": [
                      "abc",
                      "Def"
                    ],
                    "wjs": 1,
                    "pxtrk": [
                      "abc",
                      "def"
                    ],
                    "wpx": 1,
                    "ext": {
                      "dummy": "ffaa"
                    }
                  },
                  {
                    "type": 1,
                    "method": [
                      1
                    ],
                    "api": [
                      1,
                      2
                    ],
                    "jstrk": [
                      "abc",
                      "Def"
                    ],
                    "wjs": 1,
                    "pxtrk": [
                      "abc",
                      "def"
                    ],
                    "wpx": 1,
                    "ext": {
                      "dummy": "ffaa"
                    }
                  }
                ],
                "ext": {
                  "dummy": "ffaa",
                  "qty": 1,
                  "btype": [
                    3,
                    4
                  ],
                  "id": "dd"
                }
              }
            }
          },
          "ext": {
            "dummy": "ff",
            "sequence": 1,
            "pmp": {
              "ext": {
                "dummy": "ff"
              }
            }
          },
          "private": 1
        }
      ],
      "context": {
        "app": {
          "id": "abcde2345",
          "name": "android app",
          "pub": {
            "id": "8953",
            "name": "foobar.com",
            "domain": "foobar.com",
            "cat": [
              "IAB3-1",
              "IAB3-2"
            ],
            "cattax": 2,
            "ext": {
              "dummy": "ff"
            }
          },
          "content": {
            "id": "rfewa",
            "episode": 1,
            "title": "sf",
            "series": "rf",
            "season": "wed",
            "artist": "we",
            "genre": "sefw",
            "album": "edwe",
            "isrc": "ewde",
            "url": "ewfe.com",
            "cat": [
              "IAB3-1",
              "IAB3-2"
            ],
            "cattax": 2,
            "prodq": 1,
            "context": 1,
            "rating": "wqewq",
            "urating": "ewew",
            "mrating": 1,
            "keywords": "efea",
            "live": 1,
            "srcrel": 1,
            "len": 2,
            "lang": "en",
            "embed": 1,
            "producer": {
              "id": "eew",
              "name": "edew",
              "domain": "abc.com",
              "cat": [
                "IAB3-1",
                "IAB3-2"
              ],
              "cattax": 2,
              "ext": {
                "dummy": "ff"
              }
            },
            "data": [
              {
                "id": "1",
                "name": "Abcdef",
                "segment": [
                  {
                    "id": "bcdef",
                    "name": "name123",
                    "value": "acde",
                    "ext": {
                      "dummy": "ff"
                    }
                  }
                ],
                "ext": {
                  "dummy": "ff"
                }
              }
            ],
            "ext": {
              "dummy": "ff",
              "videoquality": 2
            }
          },
          "domain": "www.foobar.com",
          "cat": [
            "IAB3-1",
            "IAB3-2"
          ],
          "sectcat": [
            "zz",
            "dd"
          ],
          "pagecat": [
            "ss",
            "as"
          ],
          "cattax": 2,
          "privpolicy": 1,
          "keywords": "ewew",
          "bundle": "com.media.net",
          "storeid": "abc1234",
          "storeurl": "axcdabc.com/test123",
          "ver": "123",
          "paid": 0,
          "ext": {
            "dummy": "ff"
          }
        },
        "user": {
          "id": "55816b39711f9b5acf3b90e313ed29e51665623f",
          "buyeruid": "eewew",
          "yob": 2,
          "gender": "M",
          "keywords": "ewew",
          "consent": "abcdef",
          "geo": {
            "type": 1,
            "lat": 22.22,
            "lon": 22.2,
            "accur": 1,
            "lastfix": 1,
            "ipserv": 2,
            "country": "sd",
            "region": "eew",
            "metro": "ee",
            "city": "eew",
            "zip": "ewe",
            "utcoffset": 1,
            "ext": {
              "dummy": "ff",
              "regionfips104": "eew"
            }
          },
          "data": [
            {
              "id": "wwe",
              "name": "ee",
              "segment": [
                {
                  "id": "ew",
                  "name": "rewfe",
                  "value": "ew",
                  "ext": {
                    "dummy": "ff"
                  }
                }
              ],
              "ext": {
                "dummy": "ff"
              }
            }
          ]
        },
        "device": {
          "type": 2,
          "ua": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/537.13 (KHTML, like Gecko) Version/5.1.7 Safari/534.57.2",
          "dnt": "1",
          "lmt": 1,
          "make": "weew",
          "model": "edew",
          "os": 2,
          "osv": "hwv",
          "hwv": "ww",
          "h": 2,
          "w": 2,
          "ppi": 1,
          "pxratio": 1.2,
          "js": 1,
          "lang": "weew",
          "ip": "123.145.167.10",
          "ipv6": "123.145.167.1.3.2",
          "xff": "1.2.3.4",
          "iptr": 1,
          "carrier": "weew",
          "mccmnc": "ewew",
          "contype": 2,
          "geofetch": 2,
          "geo": {
            "type": 1,
            "lat": 22.22,
            "lon": 22.2,
            "accur": 1,
            "lastfix": 1,
            "ipserv": 2,
            "country": "sd",
            "region": "eew",
            "metro": "ee",
            "city": "eew",
            "zip": "ewe",
            "utcoffset": 1,
            "ext": {
              "dummy": "ff",
              "regionfips104": "eew"
            }
          },
          "ext": {
            "dummy": "ff",
            "flashver": "ewe"
          }
        },
        "regs": {
          "coppa": 1,
          "gdpr": 1,
          "ext": {
            "dummy": "ff"
          }
        },
        "restrictions": {
          "bcat": [
            "bb"
          ],
          "cattax": 2,
          "badv": [
            "cc"
          ],
          "bapp": [
            "nn"
          ],
          "battr": [
            1,
            2
          ],
          "ext": {
            "dummy": "ff"
          }
        }
      },
      "ext": {
        "dummy": "ff"
      },
      "package": 0
    }
  }
}
```
</details>

##### Request 2.5
```
{
  "id": "80ce30c53c16e6ede735f123ef6e32361bfc7b22",
  "at": 1,
  "test": 1,
  "tmax": 100,
  "wseat": ["a"],
  "source": {
    "fd": 1,
    "tid": "dd",
    "pchain": "dd",
    "ext": {
      "ts" : 1,
      "ds" : "ds",
      "dsmap" : "abcdefghij",
      "cert" : "abc.com/xyz/efg",
      "digest" : "digest:digest, abcde:efg",
      "dummy" : "ff"

    }
  },
  "regs": {
    "coppa": 1,
    "ext": {
      "gdpr" : 1,
      "dummy" :"ff"
    }
  },
  "ext": {
    "cattax" : 2,
    "dummy" : "ff",
    "restrictions": {
      "ext": {
        "dummy": "ff"
      }
    }
  },
  "cur": ["USD"],
  "allimps": 0,
  "wlang": ["en"],
  "bcat": ["bb"],
  "badv": ["cc"],
  "bapp": ["nn"],
  "imp": [{
    "id": "1",
    "metric": [{
      "type": "dd",
      "value": 1.0,
      "vendor": "dssf",
      "ext": {
        "dummy": "ff"
      }
    }],
    "bidfloor": 0.03,
    "bidfloorcur": "USD",
    "pmp": {
      "private_auction": 1,
      "deals": [{
        "id": "ww",
        "bidfloor": 0.0,
        "bidfloorcur": "USD",
        "at": 1,
        "wseat": ["dd", "as"],
        "wadomain": ["ss.com", "abc.com"],
        "ext": {
          "dummy": "ff"
        }
      }],
      "ext": {
        "dummy": "ff"
      }
    },
    "displaymanager": "dd",
    "displaymanagerver": "22",
    "clickbrowser": 1,
    "secure": 1,
    "iframebuster": ["abc","def"],
    "instl": 0,
    "tagid": "re",
    "exp": 1,
    "banner": {
      "id": "dd",
      "format": [
        {
          "w": 200,
          "h": 20,
          "wratio": 200,
          "hratio": 30,
          "wmin":3,
          "ext": {
            "dummy": "ffaa"
          }
        },
        {
          "w": 33,
          "h": 11,
          "wratio": 200,
          "hratio": 30,
          "wmin":3,
          "ext": {
            "dummy": "ffaa"
          }
        }],
      "h": 250,
      "w": 300,
      "btype": [3, 4],
      "battr": [1, 2],
      "topframe": 22,
      "expdir": [3, 9],
      "api": [3, 2],
      "mimes": ["application/x-shockwave-flash",
        "image/jpg"
      ],
      "pos": 0,
      "ext": {
        "qty" : 1,
        "seq" : 1,
        "context" : 2,
        "ctype" : [1],
        "unit" : 1,
        "priv" :0,
        "ptype" : 1,
        "dummy": "ffaa"
      }
    },
    "ext": {
      "ssai": 1,
      "reward" : 1,
      "admx" :  1,
      "dt" : 1,
      "dlvy": 1,
      "sequence" :1,
      "curlx" : 0,
      "ampren" : 1,
      "event": [{
        "type": 1,
        "method": [1],
        "api": [1,2],
        "jstrk": ["abc", "Def"],
        "wjs": 1,
        "pxtrk": ["abc", "def"],
        "wpx": 1,
        "ext": {
          "dummy": "ffaa"
        }
      },
        {
          "type": 1,
          "method": [1],
          "api": [1,2],
          "jstrk": ["abc", "Def"],
          "wjs": 1,
          "pxtrk": ["abc", "def"],
          "wpx": 1,
          "ext": {
            "dummy": "ffaa"
          }
        }
      ],
      "dummy": "ff"
    }
  }],
  "app": {
    "id": "abcde2345",
    "name": "android app",
    "bundle": "com.media.net",
    "domain": "www.foobar.com",
    "storeurl": "axcdabc.com/test123",
    "cat": ["IAB3-1", "IAB3-2"],
    "sectioncat": ["zz", "dd"],
    "pagecat": ["ss", "as"],
    "ver": "123",
    "privacypolicy": 1,
    "paid": 0,
    "publisher": {
      "id": "8953",
      "name": "foobar.com",
      "cat": ["IAB3-1", "IAB3-2"],
      "domain": "foobar.com",
      "ext": {
        "cattax": 2,
        "dummy": "ff"
      }
    },
    "content": {
      "id": "rfewa",
      "episode": 1,
      "title": "sf",
      "series": "rf",
      "season": "wed",
      "genre": "sefw",
      "album": "edwe",
      "artist": "we",
      "isrc": "ewde",
      "producer": {
        "id": "eew",
        "name": "edew",
        "cat": ["IAB3-1", "IAB3-2"],
        "domain": "abc.com",
        "ext": {
          "cattax": 2,
          "dummy": "ff"
        }
      },
      "url": "ewfe.com",
      "cat": ["IAB3-1", "IAB3-2"],
      "prodq": 1,
      "videoquality": 2,
      "context": 1,
      "contentrating": "wqewq",
      "userrating": "ewew",
      "qagmediarating": 1,
      "keywords": "efea",
      "livestream": 1,
      "sourcerelationship": 1,
      "len": 2,
      "language": "en",
      "embeddable": 1,
      "data": [{
        "id": "1",
        "name": "Abcdef",
        "segment": [{
          "id": "bcdef",
          "name": "name123",
          "value": "acde",
          "ext": {
            "dummy": "ff"
          }
        }],
        "ext": {
          "dummy": "ff"
        }
      }],
      "ext": {
        "cattax": 2,
        "dummy": "ff"
      }
    },
    "keywords": "ewew",
    "ext": {
      "dummy": "ff",
      "cattax": 2,
      "storeid": "abc1234"
    }
  },
  "device": {
    "ua": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_6_8) AppleWebKit/537.13 (KHTML, like Gecko) Version/5.1.7 Safari/534.57.2",
    "ip": "123.145.167.10",
    "geo": {
      "lat": 22.22,
      "lon": 22.2,
      "type": 1,
      "accuracy": 1,
      "lastfix": 1,
      "ipservice": 2,
      "country": "sd",
      "region": "eew",
      "regionfips104": "eew",
      "metro": "ee",
      "city": "eew",
      "zip": "ewe",
      "utcoffset": 1,
      "ext": {
        "dummy" : "ff"
      }
    },
    "dnt": 1,
    "lmt": 1,
    "ipv6": "123.145.167.1.3.2",
    "devicetype": 2,
    "make": "weew",
    "model": "edew",
    "os": "android",
    "osv": "hwv",
    "hwv": "ww",
    "h": 2,
    "w": 2,
    "ppi": 1,
    "pxratio": 1.2,
    "js": 1,
    "geofetch": 2,
    "flashver": "ewe",
    "language": "weew",
    "carrier": "weew",
    "mccmnc": "ewew",
    "connectiontype": 2,
    "ext": {
      "xff" : "1.2.3.4",
      "iptr" : 1,
      "dummy" : "ff"
    }
  },
  "user": {
    "id": "55816b39711f9b5acf3b90e313ed29e51665623f",
    "buyeruid": "eewew",
    "yob": 2,
    "gender": "M",
    "keywords": "ewew",
    "customdata": "ewew",
    "geo": {
      "lat": 22.22,
      "lon": 22.2,
      "type": 1,
      "accuracy": 1,
      "lastfix": 1,
      "ipservice": 2,
      "country": "sd",
      "region": "eew",
      "regionfips104": "eew",
      "metro": "ee",
      "city": "eew",
      "zip": "ewe",
      "utcoffset": 1,
      "ext": {
        "dummy" :"ff"
      }
    },
    "data": [{
      "id": "wwe",
      "name": "ee",
      "segment": [{
        "id": "ew",
        "name": "rewfe",
        "value": "ew",
        "ext": {
          "dummy" : "ff"
        }      }],
      "ext": {
        "dummy" : "ff"
      }
    }],
    "ext": {
      "consent" : "abcdef"
    }

  }
}
```
#### Sample Response Conversions -

##### Response 3.0
```
{
  "openrtb": {
    "ver": "3.0",
    "domainSpec": "adcom",
    "domainVer": "1.0",
    "response": {
      "id": "0123456789ABCDEF",
      "bidid": "7phb82pzl",
      "nbr": 2,
      "cur": "USD",
      "cdata": "cdata",
      "ext": {
        "bidresponseEXT": "bidresponseEXT"
      },
      "seatbid": [
        {
          "seat": "xyzseat",
          "bid": [
            {
              "id": "4c4uqld",
              "item": "1",
              "deal": "667fdf7",
              "price": 4.5,
              "tactic": "testtactic",
              "purl": "http://www.example.com/",
              "burl": "test/burl",
              "lurl": "test/lurl",
              "mid": "98765432134567",
              "cid": "298",
              "exp": 1,
              "macro": [
                {
                  "key": "test",
                  "value": "test2",
                  "ext": {
                    "key": "value"
                  }
                }
              ],
              "media": {
                "ad": {
                  "id": "7993593187821",
                  "adomain": [
                    "www.livelife.best"
                  ],
                  "bundle": [
                    "testbundle"
                  ],
                  "iurl": "googleusercontent.com/1.jpg",
                  "cat": [
                    "IAB14"
                  ],
                  "cattax": 2,
                  "lang": "EN",
                  "attr": [
                    6,
                    7
                  ],
                  "secure": 1,
                  "mrating": 5,
                  "init": 1,
                  "lastmod": 1,
                  "audit": {
                    "status": 1,
                    "feedback": [
                      "testfeedback"
                    ],
                    "init": 1,
                    "lastmod": 1,
                    "ext": {
                      "auditExt": "auditExt"
                    }
                  },
                  "display": {
                    "mime": "image/jpeg",
                    "api": [
                      1
                    ],
                    "ctype": 1,
                    "w": 728,
                    "h": 90,
                    "wratio": 90,
                    "hratio": 55,
                    "priv": "googleusercontent.com/1.jpg",
                    "adm": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><VAST version=\"2.0\"><Ad id=\"602833\"><Wrapper><AdSystem>Acudeo Compatible</AdSystem><VASTAdTagURI>http://demo.tremormedia.com/proddev/vast/vast_inline_linear.xml</VASTAdTagURI><Error>http://myErrorURL/wrapper/error</Error><Impression>http://myTrackingURL/wrapper/impression</Impression><Creatives><Creative AdID=\"602833\"><Linear><TrackingEvents><Tracking event=\"creativeView\">http://myTrackingURL/wrapper/creativeView</Tracking><Tracking event=\"start\">http://myTrackingURL/wrapper/start</Tracking><Tracking event=\"midpoint\">http://myTrackingURL/wrapper/midpoint</Tracking><Tracking event=\"firstQuartile\">http://myTrackingURL/wrapper/firstQuartile</Tracking><Tracking event=\"thirdQuartile\">http://myTrackingURL/wrapper/thirdQuartile</Tracking><Tracking event=\"complete\">http://myTrackingURL/wrapper/complete</Tracking><Tracking event=\"mute\">http://myTrackingURL/wrapper/mute</Tracking><Tracking event=\"unmute\">http://myTrackingURL/wrapper/unmute</Tracking><Tracking event=\"pause\">http://myTrackingURL/wrapper/pause</Tracking><Tracking event=\"resume\">http://myTrackingURL/wrapper/resume</Tracking><Tracking event=\"fullscreen\">http://myTrackingURL/wrapper/fullscreen</Tracking></TrackingEvents></Linear></Creative><Creative><Linear><VideoClicks><ClickTracking>http://myTrackingURL/wrapper/click</ClickTracking></VideoClicks></Linear></Creative><Creative AdID=\"602833-NonLinearTracking\"><NonLinearAds><TrackingEvents/></NonLinearAds></Creative></Creatives></Wrapper></Ad></VAST>",
                    "curl": "got.com/1.jpg",
                    "banner": {
                      "img": "https://somebuyer.com/creative",
                      "link": {
                        "url": "https://somebuyer.com/click",
                        "urlfb": "https://somebuyer.com",
                        "trkr": [
                          "2113",
                          "21312"
                        ],
                        "ext": {
                          "link": "link"
                        }
                      },
                      "ext": {
                        "mediaAdDisplayBannerext": "mediaAdDisplayBannerext"
                      }
                    },
                    "event": [
                      {
                        "type": 1,
                        "method": 1,
                        "url": "https://somebuyer.com/pixel",
                        "api": [
                          1,
                          2
                        ],
                        "cdata": {
                          "acct": "123"
                        },
                        "ext": {
                          "mediaAdDisplayEventExt": "mediaAdDisplayEventExt"
                        }
                      }
                    ],
                    "ext": {
                      "mediaAdDisplayExt": "mediaAdDisplayExt"
                    }
                  },
                  "ext": {
                    "mediaAdExt": "mediaAdExt"
                  }
                }
              },
              "ext": {
                "protocol": 123,
                "bidresponseSeatbidBidExt": "bidresponseSeatbidBidExt"
              }
            }
          ],
          "package": 1,
          "ext": {
            "bidresponseSeatbidExt": "bidresponseSeatbidExt"
          }
        }
      ]
    }
  }
}
```

##### Response 2.5
```
{
  "id": "0123456789ABCDEF",
  "cur": "USD",
  "customdata": "cdata",
  "seatbid": [{
    "bid": [{
      "id": "4c4uqld",
      "impid": "1",
      "price": 4.5,
      "bundle": "testbundle",
      "nurl": "http://www.example.com/",
      "burl":"test/burl",
      "lurl": "test/lurl",
      "adid": "98765432134567",
      "adm": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><VAST version=\"2.0\"><Ad id=\"602833\"><Wrapper><AdSystem>Acudeo Compatible</AdSystem><VASTAdTagURI>http://demo.tremormedia.com/proddev/vast/vast_inline_linear.xml</VASTAdTagURI><Error>http://myErrorURL/wrapper/error</Error><Impression>http://myTrackingURL/wrapper/impression</Impression><Creatives><Creative AdID=\"602833\"><Linear><TrackingEvents><Tracking event=\"creativeView\">http://myTrackingURL/wrapper/creativeView</Tracking><Tracking event=\"start\">http://myTrackingURL/wrapper/start</Tracking><Tracking event=\"midpoint\">http://myTrackingURL/wrapper/midpoint</Tracking><Tracking event=\"firstQuartile\">http://myTrackingURL/wrapper/firstQuartile</Tracking><Tracking event=\"thirdQuartile\">http://myTrackingURL/wrapper/thirdQuartile</Tracking><Tracking event=\"complete\">http://myTrackingURL/wrapper/complete</Tracking><Tracking event=\"mute\">http://myTrackingURL/wrapper/mute</Tracking><Tracking event=\"unmute\">http://myTrackingURL/wrapper/unmute</Tracking><Tracking event=\"pause\">http://myTrackingURL/wrapper/pause</Tracking><Tracking event=\"resume\">http://myTrackingURL/wrapper/resume</Tracking><Tracking event=\"fullscreen\">http://myTrackingURL/wrapper/fullscreen</Tracking></TrackingEvents></Linear></Creative><Creative><Linear><VideoClicks><ClickTracking>http://myTrackingURL/wrapper/click</ClickTracking></VideoClicks></Linear></Creative><Creative AdID=\"602833-NonLinearTracking\"><NonLinearAds><TrackingEvents/></NonLinearAds></Creative></Creatives></Wrapper></Ad></VAST>",
      "adomain": [
        "www.livelife.best"
      ],
      "iurl": "googleusercontent.com/1.jpg",
      "cid": "298",
      "crid": "7993593187821",
      "tactic":"testtactic",
      "cat": [
        "IAB14"
      ],
      "attr": [6, 7],
      "api" : 1,
      "protocol": 123,
      "qagmediarating": 5,
      "language": "EN",
      "exp": 1,
      "dealid": "667fdf7",
      "h": 90,
      "w": 728,
      "wratio": 90,
      "hratio": 55,
      "ext": {
        "audit": {
          "status": 1,
          "feedback": ["testfeedback"],
          "init": 1,
          "lastmod": 1,
          "ext": {
            "auditExt": "auditExt"
          }
        },
        "mediaAdDisplayExt": "mediaAdDisplayExt",
        "mediaAdExt": "mediaAdExt",
        "bidresponseSeatbidBidExt" : "bidresponseSeatbidBidExt",
        "protocol" : 123,
        "macro": [{
          "key" : "test",
          "value" : "test2",
          "ext" : {
            "key" : "value"
          }
        }],
        "cattax": 2,
        "secure" : 1,
        "init" : 1,
        "lastmod" : 1,
        "mime" : "image/jpeg",
        "ctype" : 1,
        "priv" : "googleusercontent.com/1.jpg",
        "curl"  : "got.com/1.jpg",
        "banner" : {
          "img" : "https://somebuyer.com/creative",
          "link" : {
            "url": "https://somebuyer.com/click",
            "urlfb": "https://somebuyer.com",
            "trkr": ["2113", "21312"],
            "ext": {"link": "link"}
          },
          "ext" : {
            "mediaAdDisplayBannerext" :  "mediaAdDisplayBannerext"}
        },
        "event": [{
          "type": 1,
          "method": 1,
          "url": "https://somebuyer.com/pixel",
          "api": [
            1,
            2
          ],
          "cdata": {
            "acct": "123"
          },
          "ext" : {
            "mediaAdDisplayEventExt" :  "mediaAdDisplayEventExt"
          }
        }]
      }
    }],
    "ext": {
      "bidresponseSeatbidExt" : "bidresponseSeatbidExt"
    },
    "seat": "xyzseat",
    "group": 1
  }],
  "ext": {
    "bidresponseEXT": "bidresponseEXT"
  },
  "bidid": "7phb82pzl",
  "nbr": 2
}
```