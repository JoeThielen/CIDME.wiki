**NOTE:  _The purpose of this article is simple to record some information related to the PUT vs PATCH (and PATCH vs PATCH) debate in the context of CIDME usage for partial updates of resources._**


***

**_WHY NOT JUST USE PUT?_**
* Per RFC5789: _The existing HTTP PUT method only allows a complete replacement of a document_


***

**General Notes**
* _Depends on Content-Type header!_

***

**HTTP PATCH RFC (RFC5789)**

_Links:_
* https://tools.ietf.org/html/rfc5789

***

**merge-patch+json METHOD (RFC7396)**
* Content-Type: application/merge-patch+json
* Then send only what is to be changed.  Set anything to be deleted as "null".

_Links:_
* https://tools.ietf.org/html/rfc7396

***

**application/json-patch+json METHOD (RFC6902)**
* Content-Type: application/json-patch+json
* **_NEEDS MORE REVIEW_**

_Links:_
* https://tools.ietf.org/html/rfc6902
* https://www.mnot.net/blog/2012/09/05/patch

***

**OTHER HELPFUL INFO:**

_Links:_
* http://stackoverflow.com/questions/24241893/rest-api-patch-or-put
* http://williamdurand.fr/2014/02/14/please-do-not-patch-like-an-idiot/
* https://philsturgeon.uk/api/2016/05/03/put-vs-patch-vs-json-patch/
