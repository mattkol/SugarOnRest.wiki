SugarOnRest error response - ErrorResponse [class](https://github.com/mattkol/SugarOnRest/blob/master/sugaronrest/src/main/java/com/sugaronrest/ErrorResponse.java) has the following properties:

| Field | Description | Comment |
| :---         |     :---      | :--- |
| statusCode   | The status code returned from SugarCRM/SuiteCRM error name or as defined internally.  |  Only 200 (HttpStatus.SC_OK) denotes s a successful request.   |
| name   | SugarCRM/SuiteCRM error name or as defined internally.    |  |
| number   | SugarCRM/SuiteCRM error nunber returned.     |    |
| message | Description of error message as returned by SugarCRM/SuiteCRM or as defined internally.   |   |
| exceptionType   | Exception type if any.    |     |
| stackTrace | Stack trace on exception.    |   |