SugarOnRest request - SugarRestResponse [class](https://github.com/mattkol/SugarOnRest/edit/master/sugaronrest/src/main/java/com/sugaronrest/SugarRestResponse.java) has the following properties:

| Field | Description | Comment |
| :---         |     :---      | :--- |
| data   | Formatted data returned by [Unirest Java]     | See more info below.    |
| jdata   | Formatted json data returned by [Unirest Java]     | This is same as "Data" but in json. It also has only values for selected fields if set in [Options](Request Options). |
| jsonRawRequest   | Raw json request as is sent to [Unirest Java]     | This can be useful for diagnostic purposes.   |
| jsonRawResponse   | Raw json response as is returned from [Unirest Java]     | This can be useful for diagnostic purposes and alternative deserialization.   |
| statusCode   | Http status code returned by [Unirest Java] or exception returned.     | Ok (200) is only valid status code.    |
| error   | Formatted error returned from [Unirest Java] or error in internal processing.     | The error model is of type [ErrorResponse](https://github.com/mattkol/SugarOnRest/blob/master/sugaronrest/src/main/java/com/sugaronrest/ErrorResponse.java).   |

<pre>


</pre>


#### Data Property Value
| Request Type | Value Type | Comment |
| :---         |     :---      | :--- |
| ReadById         |    Entity data     | Module entity data (e.g [Accounts] object). |
| BulkRead         |    Entity collection data | Module entity collection data (e.g List<[Accounts]> objects).  |
| PagedRead         |    Entity collection data | Module entity collection data (e.g List<[Accounts]> objects).  |
| Create         |    Module id     | Module entity identifier in string. |
| BulkCreate         |  Module id collection | Module identifier collection data (e.g IList in string).  |
| Update         |    Module id     | Module entity identifier in string. |
| BulkUpdate         |    Module id collection | Module identifier collection data (e.g IList in string).  |
| Delete        |    Module id     | Module entity identifier in string. |
| LinkedReadById       |  Entity data     | Module entity data (e.g [CustomAccount] object). |
| LinkedBulkRead       |  Entity collection data | Module entity collection data (e.g List<[CustomAccount]> objects).  |
| LinkedBulkRead       |  Entity collection data | Module entity collection data (e.g List<[CustomAccount]> objects).  |

[Unirest Java]
https://github.com/Mashape/unirest-java

[Accounts]: https://github.com/mattkol/SugarOnRest/blob/master/sugaronrest/src/main/java/com/sugaronrest/modules/Accounts.java

[CustomAccount]: https://github.com/mattkol/SugarOnRest/blob/master/sugaronrest/src/test/java/com/sugaronrest/tests/custommodels/CustomAcccount1.java