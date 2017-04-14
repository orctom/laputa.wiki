### Content Negotiation
It's been inspired by the `content negotiation` feature provided by `Spring MVC`.
The controller is as simple as an ordinary service bean, handling some parameters (trying to best to avoid request and response objects) and producing a `value object`.

* If the client expects `json`, serialize it to `json`
* If the client expects `xml`, serialize it to `xml`
* If the client expects web pages, a.k.a `text/html`, put the data into a template
* If the client is from corp-internal, then they can talk in some binary format such as kyro, protobuf...

