
**End Point URLs:** 
* Boilerplate Removal: http://loc/text-contents
* Tokenizer: http://loc/tokens
* Lemmatization: http://loc/lemmas
* POS Tagging: http://loc/pos-tags
* Morphological Analysis: http://loc/morph-analysis 
* Named Entity Recognition: http://loc/named-entities
 
**Online API Description**

This API will be used to process individual documents and get the annotated results in real time. This API will accept input as JSON and gives output in GATE XML or GATE JSON format.
The endpoint URL for a particular service are mentioned above, e.g. http://loc/tokens for the service of Tokenizer. To utilize the service a POST request to the endpoint URL should be made with Content-Type: application/json. 

**Request HTTP headers**

|Header Name	|Required    |Description	       |Valid Values	|Default Values   |
|:----------------------------:|:----------:|:------------------------------:|:------------:|:---------------:|  
|Content-Type|	Yes|	MIME type of request	|application/json|	n/a|
Accept-Encoding|	No|	Set if the service supports transparent compression|	gzip|	Response is not compressed (if not mentioned)|
Accept|	No|	Determine the response format, as per usual HTTP content negotiation rules|application/gate+xml application/gate+json application/json|	JSON is the default response format|

**Request Format (JSON)**

> {
  "document":"Text of the document to process",
  "documentUrl":"http://example.com/document.html",
  "mimeType":"text/html",
  "annotationSelectors":["...", "..."]
}


|Parameter Name| Required|	Description	|Valid Values	|Default Values| 
|:---------------:|:--------:|:--------------------------------------:|:---------------:|:---------------:|
|document	|No	|The document to be processed, either document or documentUrl, only one must be specified. It is an error to specify both document and documentUrl.|	JSON string representing the document content.|	n/a|
|documentUrl|	No|	The URL of the document to be processed. Either this or document parameter must be specified. It is an error to specify both. The document URL must be accessible to the service, i.e. it must be publically accessible and must not require authentication or cookies to be set to access the URL.| 	JSON String representing a publicly accessible URL.	|n/a|
|mimeType	|Yes	|The MIME type of the document to be processed. This must be one of the MIME types supported by GATE; as| text/plain for plain text documents, text/xml for XML documents, text/html for HTML documents,text/x-json-twitter for Twitter JSON format,text/x-cochrane for documents in the "Cochrane library" format, and text/x-pubmed for Pubmed format documents, text/x-mediawiki for MediaWiki format documents|	JSON is default response format |
|annotationSelectors|	No|	A list of annotation filters. Only annotations which are supported by the service will be included in the output.|A JSON list of strings representing the annotation selectors in the annotation selector syntax - AnnotationSet: AnnotationType.|	A default list of annotation selectors specified by the service definition. In most cases this will match all annotations relevant to the service and the user will not need to set this parameter explicitly.|

**Response format**

The services support two formats configured by the accept header in the request;

application/gate+xml: GATE Standoff XML output format. This is an XML based format used by GATE Developer and described in the GATE user guide.

application/gate+json (or application/json): GATE JSON output format;

GATE_JSON is a JSON format that is used by Twitter to represent entities in Tweet data. For each document, it consists of a JSON object with two properties, "text" containing the text of the document and "entities" containing the annotations as follows:

> {
>   "text":"The text of the document",
>   "entities":{
>     "SampleAnnotationType1":[
>       {
>         "indices":[0,3],
>         "feature1":"value1",
>         "feature2":"value2"
>       }
>     ],
>     "SampleAnnotationType2":[
>       {
>         "indices":[12,15],
>         "feature3":"value3"
>       }
>     ]
>   }
> }

The "entities" value is a map from annotation type to an array of annotation objects, belonging to this set, with the annotation's position within the text represented as '"indices":[start,end]' (zero-based character offsets, start inclusive, end exclusive). The annotation's features are represented as the other JSON properties of this object.

If the original document was Twitter JSON (i.e. it was sent with text/x-json-twitter MIME type), then the output JSON will attempt to preserve as far as possible the JSON structure of the original Tweet. If the original Tweet contained "entities" then the output annotations will be merged with those from the original JSON.

**Error Messages**

In case of any problem which prevent the correct execution of request, an error message is returned. The error response has an HTTP status code and a human readable message. Below is a description; 

|Status Code |	Description |
|------------|--------------|
|40x	|Problems with the user input.|
|50x	|Errors during the execution of the request.|

**Reserve an annotation job**

POST at secure endpoint URL of the service with a /reserve at the end, e.g. https://loc/text-contents/reserve for boilerplate removal.

**Request format**
>XML:
> `<reserve>`
>   `<quanitity>1</quantity>`
> `</reserve>`

>JSON:
{
  "quantity":1
}

* quantity - the number of jobs based on this service to reserve (typically 1).

**Response format**

> `<reserveResult>`
>    `<status>OK</status>`
>    `<job>{jobUrl}</job>`
>  `</reserveResult>`

> {
>   "status":"OK",
>   "jobs":[
>     "{jobUrl}"
>   ]
> }

* jobUrl - the URL at which the job can be configured using the job management API.

If the quantity parameter was greater than 1 there will be several <job> elements (XML) or several entries in the jobs array (JSON).

**References:**

This document is based on the API description at;
* http://www.annomarket.com
* https://annomarket.com/info/help/online-api.html
* https://annomarket.com/info/help/shop-api.html#reserve