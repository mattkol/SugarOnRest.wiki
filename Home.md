SugarOnRest uses [StringTemplate 4 template](https://github.com/antlr/stringtemplate4) to generate Java SugarCRM/SuiteCRM module Pojo classes and uses those classes to run SugarCRM REST API requests via  [UniRest Java](https://github.com/Mashape/unirest-java).

The module Pojo classes generator is implemented in the included [sugarcrm.pojogen](https://github.com/mattkol/SugarOnRest/tree/master/sugarcrm_pojogen) project. See sample implementation in the test folder on how the models are generated.

The following Java classes are generated:

[Generated SugarCRM module Pojo classes](https://github.com/mattkol/SugarOnRest/tree/master/sugaronrest/src/main/java/com/sugaronrest/modules)
```java
package com.sugaronrest.modules.*
```
[Generated mapping class - maps SugarCRM table names to SugarCRM module names](https://github.com/mattkol/SugarOnRest/blob/master/sugaronrest/src/main/java/com/sugaronrest/utils/ModuleMapper.java)
```java
package com.sugaronrest.utils (com.sugaronrest.utils.ModuleMapper);
```
[Generated NameOf mapping class](https://github.com/mattkol/SugarOnRest/blob/master/sugaronrest/src/main/java/com/sugaronrest/NameOf.java)
```java
package com.sugaronrest (com.sugaronrest.NameOf);
```

* [Request](https://github.com/mattkol/SugarRestSharp/wiki/Request)
* [Request Types](https://github.com/mattkol/SugarRestSharp/wiki/Request%20Types)
* [Request Options](https://github.com/mattkol/SugarRestSharp/wiki/Request%20Options)
* [Response](https://github.com/mattkol/SugarRestSharp/wiki/Response)
* [Read Module By Id](Read Module By Id)
* [Read Module Collection By Page](Read Module Collection By Page)
* [Read Module Collection](Read Module Collection)
* [Create Module](Create Module)
* [Create Module Collection](Create Module Collection)
* [Update Module](Update Module)
* [Update Module Collection](Update Module Collection)
* [Delete Module](Delete Module)
* [Linked Modules 1](Linked Modules 1)
* [Linked Modules 2](Linked Modules 2)
* [Linked Modules 3](Linked Modules 3)
* [Query Options 1](Query Options 1)
* [Query Options 2](Query Options 2)
* [Query Options 3](Query Options 3)


