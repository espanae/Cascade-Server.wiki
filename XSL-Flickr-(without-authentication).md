A version of XSL Flickr that excludes all services requiring authentication. So far, the library supports the following Flickr API methods:
* photos.getInfo
* photos.getSizes
* photosets.getPhotos

#### Uses ####

#### How to Use ####
Declare a prefix for the library namespace, import the library, define a global parameter for your API key and you're set to go.

#### Requirements ####
* Cascade Server with XSLT 1.0

#### Background ####
1. After seeing Matt Carter's "Blogging and Photo Gallery" presentation, I began using Norman Walsh's XSL library (specifically flickr1.xsl) to leverage Flickr's API in Cascade Server.
2. In June 2014, the entire library stopped working because this externally hosted namespace went offline:
[http://nwalsh.com/xslt/ext/com.nwalsh.xslt.Digest](http://nwalsh.com/xslt/ext/com.nwalsh.xslt.Digest).
3. To get around this, I've compiled a version of the library that excludes any code referencing the depracated namespace.

#### Related Links ####
[Matt Carter's 2011 presentation](http://mdcarter.people.unm.edu/csuc11/presentations/csuc11/index.html)

[XSL Flickr library by Norman Walsh](http://norman.walsh.name/2005/projects/xslflickr)