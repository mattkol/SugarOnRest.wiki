## Basic Usage
This sample usage shows how to read "Account" module entity collection data with linked modules (link "Cases" and "Leads" modules). For more request options make changes to the [Options parameter](Request Options).

This implements the **_get_entry_list_** SugarCRM REST API method setting the **_link_name_to_fields_array_** parameter.

```java
package com.sugaronrest.tests;

import com.fasterxml.jackson.databind.JavaType;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.sugaronrest.*;
import com.sugaronrest.modules.*;
import com.sugaronrest.tests.custommodels.CustomAcccount3;
import com.sugaronrest.utils.JsonObjectMapper;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

String url = "http://demo.suiteondemand.com/service/v4_1/rest.php";
String username = "will";
String password = "will";

SugarRestClient client = new SugarRestClient(url, username, password);

SugarRestRequest request = new SugarRestRequest(RequestType.LinkedBulkRead);
request.setModuleName("Accounts");
request.getOptions().setMaxResult(5);

List<String> selectedFields = new ArrayList<String>();

selectedFields.add(NameOf.Accounts.Id);
selectedFields.add(NameOf.Accounts.Name);
selectedFields.add(NameOf.Accounts.Industry);
selectedFields.add(NameOf.Accounts.Website);
selectedFields.add(NameOf.Accounts.ShippingAddressCity);

request.getOptions().setSelectFields(selectedFields);

Map<Object, List<String>> linkedListInfo = new HashMap<Object, List<String>>();

linkedListInfo.put(Cases.class, null);
linkedListInfo.put("Contacts", new ArrayList<String>());
request.getOptions().setLinkedModules(linkedListInfo);

SugarRestResponse response = client.execute(request);
```

### Custom model
```java 
package com.sugaronrest.tests.custommodels;

import com.fasterxml.jackson.annotation.JsonIgnoreProperties;
import com.fasterxml.jackson.annotation.JsonProperty;
import com.sugaronrest.modules.*;
import java.util.List;


@JsonIgnoreProperties(ignoreUnknown = true)
public class CustomAcccount3  extends Accounts {

    public List<Leads> getContactLink() {
        return contactLink;
    }

    public void setContactLink(List<Contacts> value) {
        contactLink = value;
    }

    public List<Cases> getCaseLink() {
        return caseLink;
    }

    public void setCaseLink(List<Cases> value) {
        caseLink = value;
    }

    @JsonProperty("contacts")
    private List<Contacts> contactLink;

    @JsonProperty("cases")
    private List<Cases> caseLink;
}
```

### Response (Data)
```java
getData() = null

String jsonData = response.getJData();

// Deserialize json data to custom object
ObjectMapper mapper = JsonObjectMapper.getMapper();
JavaType type = mapper.getTypeFactory().constructCollectionType(ArrayList.class, CustomAcccount3.class) ;
List<CustomAcccount3> customAccounts = mapper.readValue(jsonData, type);
```

### Response (getJData())
```java 
[
  {
    "website": "www.beanssection.edu",
    "cases": [
      {
        "description": "",
        "modified_user_id": "1",
        "assigned_user_id": "seed_max_id",
        "type": "",
        "priority": "P3",
        "created_by": "1",
        "resolution": "",
        "work_log": "",
        "deleted": "0",
        "account_id": "1038295e-6960-3a32-289d-5876627679e2",
        "date_modified": "2017-01-11 16:51:02",
        "name": "Need assistance with large customization",
        "date_entered": "2017-01-11 16:51:02",
        "case_number": "28",
        "id": "15a99525-8583-293c-b9cd-5876620c91e5",
        "status": "Open_New"
      }
    ],
    "name": "Lexington Shores Corp",
    "industry": "Energy",
    "id": "1038295e-6960-3a32-289d-5876627679e2",
    "shipping_address_city": "Cupertino",
    "contacts": [
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Trade Show",
        "phone_work": "(593) 811-8009",
        "description": "",
        "alt_address_street": "",
        "title": "VP Operations",
        "primary_address_country": "USA",
        "primary_address_city": "San Francisco",
        "phone_home": "(771) 887-8862",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "26e6920a-a8d6-e68e-ede7-587662289d13",
        "department": "",
        "first_name": "Mamie",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "82438",
        "phone_mobile": "(822) 416-4446",
        "phone_fax": "",
        "primary_address_street": "48920 San Carlos Ave",
        "assistant": "",
        "last_name": "Schloss",
        "primary_address_state": "CA",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_max_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Direct Mail",
        "phone_work": "(435) 714-1122",
        "description": "",
        "alt_address_street": "",
        "title": "VP Operations",
        "primary_address_country": "USA",
        "primary_address_city": "Sunnyvale",
        "phone_home": "(379) 785-0208",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "4ee4ff0a-be05-ae24-ccaa-587662f5cc22",
        "department": "",
        "first_name": "Suzette",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "76158",
        "phone_mobile": "(619) 523-4578",
        "phone_fax": "",
        "primary_address_street": "345 Sugar Blvd.",
        "assistant": "",
        "last_name": "Dames",
        "primary_address_state": "CA",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_max_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      }
    ]
  },
  {
    "website": "www.hrinfo.com",
    "cases": [
      {
        "description": "",
        "modified_user_id": "1",
        "assigned_user_id": "seed_chris_id",
        "type": "",
        "priority": "P1",
        "created_by": "1",
        "resolution": "",
        "work_log": "",
        "deleted": "0",
        "account_id": "13441586-9c1d-66d7-89ac-587662562409",
        "date_modified": "2017-01-11 16:51:02",
        "name": "Need assistance with large customization",
        "date_entered": "2017-01-11 16:51:02",
        "case_number": "5",
        "id": "19a63b88-952c-82c8-ec2b-58766272ae3a",
        "status": "Open_Assigned"
      }
    ],
    "name": "P Piper & Sons",
    "industry": "Insurance",
    "id": "13441586-9c1d-66d7-89ac-587662562409",
    "shipping_address_city": "Salt Lake City",
    "contacts": [
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Campaign",
        "phone_work": "(831) 102-7707",
        "description": "",
        "alt_address_street": "",
        "title": "Director Operations",
        "primary_address_country": "USA",
        "primary_address_city": "Persistance",
        "phone_home": "(794) 835-9543",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "3368273a-e1c5-ec8b-a80c-587662d513c2",
        "department": "",
        "first_name": "Amie",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "39501",
        "phone_mobile": "(747) 062-4354",
        "phone_fax": "",
        "primary_address_street": "9 IBM Path",
        "assistant": "",
        "last_name": "Ashurst",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_chris_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Trade Show",
        "phone_work": "(043) 465-5676",
        "description": "",
        "alt_address_street": "",
        "title": "Senior Product Manager",
        "primary_address_country": "USA",
        "primary_address_city": "St. Petersburg",
        "phone_home": "(411) 092-7127",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "638d309b-a8c6-0d98-71e5-587662b93638",
        "department": "",
        "first_name": "Carol",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "22015",
        "phone_mobile": "(446) 994-1008",
        "phone_fax": "",
        "primary_address_street": "48920 San Carlos Ave",
        "assistant": "",
        "last_name": "Nugent",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_chris_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      }
    ]
  },
  {
    "website": "www.sugarphone.tv",
    "cases": [
      {
        "description": "",
        "modified_user_id": "1",
        "assigned_user_id": "seed_sally_id",
        "type": "",
        "priority": "P2",
        "created_by": "1",
        "resolution": "",
        "work_log": "",
        "deleted": "0",
        "account_id": "26d6061c-dceb-ffef-ae86-58766247c253",
        "date_modified": "2017-01-11 16:51:02",
        "name": "Need assistance with large customization",
        "date_entered": "2017-01-11 16:51:02",
        "case_number": "10",
        "id": "6e2c0382-bce0-d576-99eb-5876622ac275",
        "status": "Closed_Rejected"
      }
    ],
    "name": "SuperG Tech",
    "industry": "Finance",
    "id": "26d6061c-dceb-ffef-ae86-58766247c253",
    "shipping_address_city": "Salt Lake City",
    "contacts": [
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Employee",
        "phone_work": "(862) 700-2362",
        "description": "",
        "alt_address_street": "",
        "title": "Director Sales",
        "primary_address_country": "USA",
        "primary_address_city": "Alabama",
        "phone_home": "(808) 275-4196",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "53304e72-0de3-db74-a149-587662b007a6",
        "department": "",
        "first_name": "Susan",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "46432",
        "phone_mobile": "(147) 461-6223",
        "phone_fax": "",
        "primary_address_street": "999 Baker Way",
        "assistant": "",
        "last_name": "Patel",
        "primary_address_state": "CA",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_sally_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Web Site",
        "phone_work": "(578) 876-4051",
        "description": "",
        "alt_address_street": "",
        "title": "VP Sales",
        "primary_address_country": "USA",
        "primary_address_city": "Sunnyvale",
        "phone_home": "(007) 658-0998",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "8aa8bc51-7dbd-55e8-8f0f-58766229934a",
        "department": "",
        "first_name": "Felipe",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "19541",
        "phone_mobile": "(551) 214-9971",
        "phone_fax": "",
        "primary_address_street": "67321 West Siam St.",
        "assistant": "",
        "last_name": "Delong",
        "primary_address_state": "CA",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_sally_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      }
    ]
  },
  {
    "website": "www.sectionsales.org",
    "cases": [
      {
        "description": "",
        "modified_user_id": "1",
        "assigned_user_id": "seed_sally_id",
        "type": "",
        "priority": "P3",
        "created_by": "1",
        "resolution": "",
        "work_log": "",
        "deleted": "0",
        "account_id": "2750c059-4f18-23d0-7b75-5876628fd436",
        "date_modified": "2017-01-11 16:51:02",
        "name": "Need assistance with large customization",
        "date_entered": "2017-01-11 16:51:02",
        "case_number": "46",
        "id": "2bf4871f-1880-d78d-1b3b-5876622c97e5",
        "status": "Open_New"
      }
    ],
    "name": "Nelson Inc",
    "industry": "Media",
    "id": "2750c059-4f18-23d0-7b75-5876628fd436",
    "shipping_address_city": "Denver",
    "contacts": [
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Partner",
        "phone_work": "(264) 641-2825",
        "description": "",
        "alt_address_street": "",
        "title": "Senior Product Manager",
        "primary_address_country": "USA",
        "primary_address_city": "San Jose",
        "phone_home": "(982) 446-6830",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "46567731-0c8a-3648-f475-587662947270",
        "department": "",
        "first_name": "Dorothea",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "23024",
        "phone_mobile": "(950) 370-3126",
        "phone_fax": "",
        "primary_address_street": "1715 Scott Dr",
        "assistant": "",
        "last_name": "Landes",
        "primary_address_state": "CA",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_sally_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Partner",
        "phone_work": "(540) 410-6680",
        "description": "",
        "alt_address_street": "",
        "title": "Director Operations",
        "primary_address_country": "USA",
        "primary_address_city": "Alabama",
        "phone_home": "(065) 694-1724",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "51c30a66-9f83-8052-48ea-58766287ac17",
        "department": "",
        "first_name": "Laurel",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "36805",
        "phone_mobile": "(989) 412-8862",
        "phone_fax": "",
        "primary_address_street": "123 Anywhere Street",
        "assistant": "",
        "last_name": "Schubert",
        "primary_address_state": "CA",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_sally_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Campaign",
        "phone_work": "(802) 479-2008",
        "description": "",
        "alt_address_street": "",
        "title": "IT Developer",
        "primary_address_country": "USA",
        "primary_address_city": "Sunnyvale",
        "phone_home": "(659) 381-8580",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "c0749fcd-0ef7-79f9-fba5-587662cf14b7",
        "department": "",
        "first_name": "Jodi",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "94568",
        "phone_mobile": "(733) 037-3005",
        "phone_fax": "",
        "primary_address_street": "321 University Ave.",
        "assistant": "",
        "last_name": "Laney",
        "primary_address_state": "CA",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_sally_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      }
    ]
  },
  {
    "website": "www.veganqa.info",
    "cases": [
      {
        "description": "",
        "modified_user_id": "1",
        "assigned_user_id": "seed_will_id",
        "type": "",
        "priority": "P2",
        "created_by": "1",
        "resolution": "",
        "work_log": "",
        "deleted": "0",
        "account_id": "290a517c-9470-e663-775b-58766246fcb3",
        "date_modified": "2017-01-11 16:51:02",
        "name": "System not responding",
        "date_entered": "2017-01-11 16:51:02",
        "case_number": "11",
        "id": "2d409f53-53a3-3cd0-4e0f-587662e358bf",
        "status": "Closed_Rejected"
      }
    ],
    "name": "5D Investments",
    "industry": "Consulting",
    "id": "290a517c-9470-e663-775b-58766246fcb3",
    "shipping_address_city": "San Mateo",
    "contacts": [
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Partner",
        "phone_work": "(012) 200-0584",
        "description": "",
        "alt_address_street": "",
        "title": "Senior Product Manager",
        "primary_address_country": "USA",
        "primary_address_city": "San Jose",
        "phone_home": "(804) 629-8299",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "1c3f0933-7444-aafd-aeca-587662e5c391",
        "department": "",
        "first_name": "Taylor",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "79191",
        "phone_mobile": "(425) 265-9180",
        "phone_fax": "",
        "primary_address_street": "1715 Scott Dr",
        "assistant": "",
        "last_name": "Henriques",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_will_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Conference",
        "phone_work": "(213) 299-4039",
        "description": "",
        "alt_address_street": "",
        "title": "VP Sales",
        "primary_address_country": "USA",
        "primary_address_city": "St. Petersburg",
        "phone_home": "(265) 053-4575",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "665afa17-d183-6447-e731-587662fb80ae",
        "department": "",
        "first_name": "Ezra",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "36584",
        "phone_mobile": "(739) 878-1456",
        "phone_fax": "",
        "primary_address_street": "999 Baker Way",
        "assistant": "",
        "last_name": "Dubuque",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_will_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Existing Customer",
        "phone_work": "(659) 231-2248",
        "description": "",
        "alt_address_street": "",
        "title": "VP Operations",
        "primary_address_country": "USA",
        "primary_address_city": "Cupertino",
        "phone_home": "(631) 053-7081",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "955581c9-623b-51b0-107e-587662511220",
        "department": "",
        "first_name": "Rachel",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "18365",
        "phone_mobile": "(081) 697-1785",
        "phone_fax": "",
        "primary_address_street": "111 Silicon Valley Road",
        "assistant": "",
        "last_name": "Hick",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_will_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Direct Mail",
        "phone_work": "(609) 178-5331",
        "description": "",
        "alt_address_street": "",
        "title": "VP Operations",
        "primary_address_country": "USA",
        "primary_address_city": "Santa Monica",
        "phone_home": "(059) 368-3408",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "a9dab12d-dabf-87b4-7311-58766219d000",
        "department": "",
        "first_name": "Kasey",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "31936",
        "phone_mobile": "(626) 776-0566",
        "phone_fax": "",
        "primary_address_street": "9 IBM Path",
        "assistant": "",
        "last_name": "Dunlap",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_will_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Employee",
        "phone_work": "(669) 634-1321",
        "description": "",
        "alt_address_street": "",
        "title": "IT Developer",
        "primary_address_country": "USA",
        "primary_address_city": "Salt Lake City",
        "phone_home": "(147) 839-4511",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "aa34341a-93c1-f2a0-cfa4-587662a5985b",
        "department": "",
        "first_name": "Morgan",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "39704",
        "phone_mobile": "(284) 849-1493",
        "phone_fax": "",
        "primary_address_street": "999 Baker Way",
        "assistant": "",
        "last_name": "Jayne",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_will_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "Campaign",
        "phone_work": "(710) 066-6359",
        "description": "",
        "alt_address_street": "",
        "title": "IT Developer",
        "primary_address_country": "USA",
        "primary_address_city": "Santa Fe",
        "phone_home": "(277) 096-6928",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "cc8be82d-0c21-fb76-aee8-587662955e36",
        "department": "",
        "first_name": "Stanford",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "30278",
        "phone_mobile": "(911) 596-1721",
        "phone_fax": "",
        "primary_address_street": "1715 Scott Dr",
        "assistant": "",
        "last_name": "Lansford",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_will_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      },
      {
        "alt_address_city": "",
        "birthdate": "",
        "lead_source": "",
        "phone_work": "(943) 868-9616",
        "description": "",
        "alt_address_street": "",
        "title": "VP Sales",
        "primary_address_country": "USA",
        "primary_address_city": "St. Petersburg",
        "phone_home": "(467) 624-1819",
        "alt_address_country": "",
        "date_entered": "2017-01-11 16:51:02",
        "id": "d053023a-bf28-22e3-d02a-587662976af5",
        "department": "",
        "first_name": "Allie",
        "campaign_id": "",
        "alt_address_state": "",
        "primary_address_postalcode": "97942",
        "phone_mobile": "(021) 766-4041",
        "phone_fax": "",
        "primary_address_street": "123 Anywhere Street",
        "assistant": "",
        "last_name": "Beresford",
        "primary_address_state": "NY",
        "reports_to_id": "",
        "modified_user_id": "1",
        "phone_other": "",
        "assigned_user_id": "seed_will_id",
        "created_by": "1",
        "deleted": "0",
        "alt_address_postalcode": "",
        "date_modified": "2017-01-11 16:51:02",
        "assistant_phone": "",
        "salutation": "",
        "do_not_call": "0"
      }
    ]
  }
]
```

### Response (getJsonRawRequest())
```json 
{
  "method": "get_entry_list",
  "input_type": "json",
  "response_type": "json",
  "rest_data": {
    "session": "f7aehm6pu26mpjrirklnh5uis4",
    "module_name": "Accounts",
    "query": "",
    "order_by": "",
    "offset": 0,
    "select_fields": [
      "id",
      "name",
      "industry",
      "website",
      "shipping_address_city"
    ],
    "link_name_to_fields_array": [
      {
        "name": "cases",
        "value": [
          "id",
          "name",
          "date_entered",
          "date_modified",
          "modified_user_id",
          "created_by",
          "description",
          "deleted",
          "assigned_user_id",
          "case_number",
          "type",
          "status",
          "priority",
          "resolution",
          "work_log",
          "account_id"
        ]
      },
      {
        "name": "contacts",
        "value": [
          "id",
          "date_entered",
          "date_modified",
          "modified_user_id",
          "created_by",
          "description",
          "deleted",
          "assigned_user_id",
          "salutation",
          "first_name",
          "last_name",
          "title",
          "department",
          "do_not_call",
          "phone_home",
          "phone_mobile",
          "phone_work",
          "phone_other",
          "phone_fax",
          "primary_address_street",
          "primary_address_city",
          "primary_address_state",
          "primary_address_postalcode",
          "primary_address_country",
          "alt_address_street",
          "alt_address_city",
          "alt_address_state",
          "alt_address_postalcode",
          "alt_address_country",
          "assistant",
          "assistant_phone",
          "lead_source",
          "reports_to_id",
          "birthdate",
          "campaign_id"
        ]
      }
    ],
    "max_results": 5,
    "deleted": 0,
    "favorites": false
  }
}
```

### Response (getJsonRawResponse())
```json  
{
  "total_count": "50",
  "relationship_list": [
    {
      "link_list": [
        {
          "records": [
            {
              "link_value": {
                "description": {
                  "name": "description",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_max_id"
                },
                "type": {
                  "name": "type",
                  "value": ""
                },
                "priority": {
                  "name": "priority",
                  "value": "P3"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "resolution": {
                  "name": "resolution",
                  "value": ""
                },
                "work_log": {
                  "name": "work_log",
                  "value": ""
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "account_id": {
                  "name": "account_id",
                  "value": "1038295e-6960-3a32-289d-5876627679e2"
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "name": {
                  "name": "name",
                  "value": "Need assistance with large customization"
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "case_number": {
                  "name": "case_number",
                  "value": "28"
                },
                "id": {
                  "name": "id",
                  "value": "15a99525-8583-293c-b9cd-5876620c91e5"
                },
                "status": {
                  "name": "status",
                  "value": "Open_New"
                }
              }
            }
          ],
          "name": "cases"
        },
        {
          "records": [
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Trade Show"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(593) 811-8009"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "VP Operations"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "San Francisco"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(771) 887-8862"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "26e6920a-a8d6-e68e-ede7-587662289d13"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Mamie"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "82438"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(822) 416-4446"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "48920 San Carlos Ave"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Schloss"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "CA"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_max_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Direct Mail"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(435) 714-1122"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "VP Operations"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Sunnyvale"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(379) 785-0208"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "4ee4ff0a-be05-ae24-ccaa-587662f5cc22"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Suzette"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "76158"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(619) 523-4578"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "345 Sugar Blvd."
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Dames"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "CA"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_max_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            }
          ],
          "name": "contacts"
        }
      ]
    },
    {
      "link_list": [
        {
          "records": [
            {
              "link_value": {
                "description": {
                  "name": "description",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_chris_id"
                },
                "type": {
                  "name": "type",
                  "value": ""
                },
                "priority": {
                  "name": "priority",
                  "value": "P1"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "resolution": {
                  "name": "resolution",
                  "value": ""
                },
                "work_log": {
                  "name": "work_log",
                  "value": ""
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "account_id": {
                  "name": "account_id",
                  "value": "13441586-9c1d-66d7-89ac-587662562409"
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "name": {
                  "name": "name",
                  "value": "Need assistance with large customization"
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "case_number": {
                  "name": "case_number",
                  "value": "5"
                },
                "id": {
                  "name": "id",
                  "value": "19a63b88-952c-82c8-ec2b-58766272ae3a"
                },
                "status": {
                  "name": "status",
                  "value": "Open_Assigned"
                }
              }
            }
          ],
          "name": "cases"
        },
        {
          "records": [
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Campaign"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(831) 102-7707"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "Director Operations"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Persistance"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(794) 835-9543"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "3368273a-e1c5-ec8b-a80c-587662d513c2"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Amie"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "39501"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(747) 062-4354"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "9 IBM Path"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Ashurst"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_chris_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Trade Show"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(043) 465-5676"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "Senior Product Manager"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "St. Petersburg"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(411) 092-7127"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "638d309b-a8c6-0d98-71e5-587662b93638"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Carol"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "22015"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(446) 994-1008"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "48920 San Carlos Ave"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Nugent"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_chris_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            }
          ],
          "name": "contacts"
        }
      ]
    },
    {
      "link_list": [
        {
          "records": [
            {
              "link_value": {
                "description": {
                  "name": "description",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_sally_id"
                },
                "type": {
                  "name": "type",
                  "value": ""
                },
                "priority": {
                  "name": "priority",
                  "value": "P2"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "resolution": {
                  "name": "resolution",
                  "value": ""
                },
                "work_log": {
                  "name": "work_log",
                  "value": ""
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "account_id": {
                  "name": "account_id",
                  "value": "26d6061c-dceb-ffef-ae86-58766247c253"
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "name": {
                  "name": "name",
                  "value": "Need assistance with large customization"
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "case_number": {
                  "name": "case_number",
                  "value": "10"
                },
                "id": {
                  "name": "id",
                  "value": "6e2c0382-bce0-d576-99eb-5876622ac275"
                },
                "status": {
                  "name": "status",
                  "value": "Closed_Rejected"
                }
              }
            }
          ],
          "name": "cases"
        },
        {
          "records": [
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Employee"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(862) 700-2362"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "Director Sales"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Alabama"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(808) 275-4196"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "53304e72-0de3-db74-a149-587662b007a6"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Susan"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "46432"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(147) 461-6223"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "999 Baker Way"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Patel"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "CA"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_sally_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Web Site"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(578) 876-4051"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "VP Sales"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Sunnyvale"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(007) 658-0998"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "8aa8bc51-7dbd-55e8-8f0f-58766229934a"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Felipe"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "19541"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(551) 214-9971"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "67321 West Siam St."
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Delong"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "CA"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_sally_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            }
          ],
          "name": "contacts"
        }
      ]
    },
    {
      "link_list": [
        {
          "records": [
            {
              "link_value": {
                "description": {
                  "name": "description",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_sally_id"
                },
                "type": {
                  "name": "type",
                  "value": ""
                },
                "priority": {
                  "name": "priority",
                  "value": "P3"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "resolution": {
                  "name": "resolution",
                  "value": ""
                },
                "work_log": {
                  "name": "work_log",
                  "value": ""
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "account_id": {
                  "name": "account_id",
                  "value": "2750c059-4f18-23d0-7b75-5876628fd436"
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "name": {
                  "name": "name",
                  "value": "Need assistance with large customization"
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "case_number": {
                  "name": "case_number",
                  "value": "46"
                },
                "id": {
                  "name": "id",
                  "value": "2bf4871f-1880-d78d-1b3b-5876622c97e5"
                },
                "status": {
                  "name": "status",
                  "value": "Open_New"
                }
              }
            }
          ],
          "name": "cases"
        },
        {
          "records": [
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Partner"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(264) 641-2825"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "Senior Product Manager"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "San Jose"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(982) 446-6830"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "46567731-0c8a-3648-f475-587662947270"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Dorothea"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "23024"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(950) 370-3126"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "1715 Scott Dr"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Landes"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "CA"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_sally_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Partner"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(540) 410-6680"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "Director Operations"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Alabama"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(065) 694-1724"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "51c30a66-9f83-8052-48ea-58766287ac17"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Laurel"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "36805"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(989) 412-8862"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "123 Anywhere Street"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Schubert"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "CA"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_sally_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Campaign"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(802) 479-2008"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "IT Developer"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Sunnyvale"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(659) 381-8580"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "c0749fcd-0ef7-79f9-fba5-587662cf14b7"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Jodi"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "94568"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(733) 037-3005"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "321 University Ave."
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Laney"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "CA"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_sally_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            }
          ],
          "name": "contacts"
        }
      ]
    },
    {
      "link_list": [
        {
          "records": [
            {
              "link_value": {
                "description": {
                  "name": "description",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_will_id"
                },
                "type": {
                  "name": "type",
                  "value": ""
                },
                "priority": {
                  "name": "priority",
                  "value": "P2"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "resolution": {
                  "name": "resolution",
                  "value": ""
                },
                "work_log": {
                  "name": "work_log",
                  "value": ""
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "account_id": {
                  "name": "account_id",
                  "value": "290a517c-9470-e663-775b-58766246fcb3"
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "name": {
                  "name": "name",
                  "value": "System not responding"
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "case_number": {
                  "name": "case_number",
                  "value": "11"
                },
                "id": {
                  "name": "id",
                  "value": "2d409f53-53a3-3cd0-4e0f-587662e358bf"
                },
                "status": {
                  "name": "status",
                  "value": "Closed_Rejected"
                }
              }
            }
          ],
          "name": "cases"
        },
        {
          "records": [
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Partner"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(012) 200-0584"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "Senior Product Manager"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "San Jose"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(804) 629-8299"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "1c3f0933-7444-aafd-aeca-587662e5c391"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Taylor"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "79191"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(425) 265-9180"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "1715 Scott Dr"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Henriques"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_will_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Conference"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(213) 299-4039"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "VP Sales"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "St. Petersburg"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(265) 053-4575"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "665afa17-d183-6447-e731-587662fb80ae"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Ezra"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "36584"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(739) 878-1456"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "999 Baker Way"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Dubuque"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_will_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Existing Customer"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(659) 231-2248"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "VP Operations"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Cupertino"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(631) 053-7081"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "955581c9-623b-51b0-107e-587662511220"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Rachel"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "18365"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(081) 697-1785"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "111 Silicon Valley Road"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Hick"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_will_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Direct Mail"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(609) 178-5331"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "VP Operations"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Santa Monica"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(059) 368-3408"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "a9dab12d-dabf-87b4-7311-58766219d000"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Kasey"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "31936"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(626) 776-0566"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "9 IBM Path"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Dunlap"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_will_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Employee"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(669) 634-1321"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "IT Developer"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Salt Lake City"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(147) 839-4511"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "aa34341a-93c1-f2a0-cfa4-587662a5985b"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Morgan"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "39704"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(284) 849-1493"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "999 Baker Way"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Jayne"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_will_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": "Campaign"
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(710) 066-6359"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "IT Developer"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "Santa Fe"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(277) 096-6928"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "cc8be82d-0c21-fb76-aee8-587662955e36"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Stanford"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "30278"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(911) 596-1721"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "1715 Scott Dr"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Lansford"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_will_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            },
            {
              "link_value": {
                "alt_address_city": {
                  "name": "alt_address_city",
                  "value": ""
                },
                "birthdate": {
                  "name": "birthdate",
                  "value": ""
                },
                "lead_source": {
                  "name": "lead_source",
                  "value": ""
                },
                "phone_work": {
                  "name": "phone_work",
                  "value": "(943) 868-9616"
                },
                "description": {
                  "name": "description",
                  "value": ""
                },
                "alt_address_street": {
                  "name": "alt_address_street",
                  "value": ""
                },
                "title": {
                  "name": "title",
                  "value": "VP Sales"
                },
                "primary_address_country": {
                  "name": "primary_address_country",
                  "value": "USA"
                },
                "primary_address_city": {
                  "name": "primary_address_city",
                  "value": "St. Petersburg"
                },
                "phone_home": {
                  "name": "phone_home",
                  "value": "(467) 624-1819"
                },
                "alt_address_country": {
                  "name": "alt_address_country",
                  "value": ""
                },
                "date_entered": {
                  "name": "date_entered",
                  "value": "2017-01-11 16:51:02"
                },
                "id": {
                  "name": "id",
                  "value": "d053023a-bf28-22e3-d02a-587662976af5"
                },
                "department": {
                  "name": "department",
                  "value": ""
                },
                "first_name": {
                  "name": "first_name",
                  "value": "Allie"
                },
                "campaign_id": {
                  "name": "campaign_id",
                  "value": ""
                },
                "alt_address_state": {
                  "name": "alt_address_state",
                  "value": ""
                },
                "primary_address_postalcode": {
                  "name": "primary_address_postalcode",
                  "value": "97942"
                },
                "phone_mobile": {
                  "name": "phone_mobile",
                  "value": "(021) 766-4041"
                },
                "phone_fax": {
                  "name": "phone_fax",
                  "value": ""
                },
                "primary_address_street": {
                  "name": "primary_address_street",
                  "value": "123 Anywhere Street"
                },
                "assistant": {
                  "name": "assistant",
                  "value": ""
                },
                "last_name": {
                  "name": "last_name",
                  "value": "Beresford"
                },
                "primary_address_state": {
                  "name": "primary_address_state",
                  "value": "NY"
                },
                "reports_to_id": {
                  "name": "reports_to_id",
                  "value": ""
                },
                "modified_user_id": {
                  "name": "modified_user_id",
                  "value": "1"
                },
                "phone_other": {
                  "name": "phone_other",
                  "value": ""
                },
                "assigned_user_id": {
                  "name": "assigned_user_id",
                  "value": "seed_will_id"
                },
                "created_by": {
                  "name": "created_by",
                  "value": "1"
                },
                "deleted": {
                  "name": "deleted",
                  "value": "0"
                },
                "alt_address_postalcode": {
                  "name": "alt_address_postalcode",
                  "value": ""
                },
                "date_modified": {
                  "name": "date_modified",
                  "value": "2017-01-11 16:51:02"
                },
                "assistant_phone": {
                  "name": "assistant_phone",
                  "value": ""
                },
                "salutation": {
                  "name": "salutation",
                  "value": ""
                },
                "do_not_call": {
                  "name": "do_not_call",
                  "value": "0"
                }
              }
            }
          ],
          "name": "contacts"
        }
      ]
    }
  ],
  "entry_list": [
    {
      "name_value_list": {
        "website": {
          "name": "website",
          "value": "www.beanssection.edu"
        },
        "name": {
          "name": "name",
          "value": "Lexington Shores Corp"
        },
        "industry": {
          "name": "industry",
          "value": "Energy"
        },
        "id": {
          "name": "id",
          "value": "1038295e-6960-3a32-289d-5876627679e2"
        },
        "shipping_address_city": {
          "name": "shipping_address_city",
          "value": "Cupertino"
        }
      },
      "id": "1038295e-6960-3a32-289d-5876627679e2",
      "module_name": "Accounts"
    },
    {
      "name_value_list": {
        "website": {
          "name": "website",
          "value": "www.hrinfo.com"
        },
        "name": {
          "name": "name",
          "value": "P Piper & Sons"
        },
        "industry": {
          "name": "industry",
          "value": "Insurance"
        },
        "id": {
          "name": "id",
          "value": "13441586-9c1d-66d7-89ac-587662562409"
        },
        "shipping_address_city": {
          "name": "shipping_address_city",
          "value": "Salt Lake City"
        }
      },
      "id": "13441586-9c1d-66d7-89ac-587662562409",
      "module_name": "Accounts"
    },
    {
      "name_value_list": {
        "website": {
          "name": "website",
          "value": "www.sugarphone.tv"
        },
        "name": {
          "name": "name",
          "value": "SuperG Tech"
        },
        "industry": {
          "name": "industry",
          "value": "Finance"
        },
        "id": {
          "name": "id",
          "value": "26d6061c-dceb-ffef-ae86-58766247c253"
        },
        "shipping_address_city": {
          "name": "shipping_address_city",
          "value": "Salt Lake City"
        }
      },
      "id": "26d6061c-dceb-ffef-ae86-58766247c253",
      "module_name": "Accounts"
    },
    {
      "name_value_list": {
        "website": {
          "name": "website",
          "value": "www.sectionsales.org"
        },
        "name": {
          "name": "name",
          "value": "Nelson Inc"
        },
        "industry": {
          "name": "industry",
          "value": "Media"
        },
        "id": {
          "name": "id",
          "value": "2750c059-4f18-23d0-7b75-5876628fd436"
        },
        "shipping_address_city": {
          "name": "shipping_address_city",
          "value": "Denver"
        }
      },
      "id": "2750c059-4f18-23d0-7b75-5876628fd436",
      "module_name": "Accounts"
    },
    {
      "name_value_list": {
        "website": {
          "name": "website",
          "value": "www.veganqa.info"
        },
        "name": {
          "name": "name",
          "value": "5D Investments"
        },
        "industry": {
          "name": "industry",
          "value": "Consulting"
        },
        "id": {
          "name": "id",
          "value": "290a517c-9470-e663-775b-58766246fcb3"
        },
        "shipping_address_city": {
          "name": "shipping_address_city",
          "value": "San Mateo"
        }
      },
      "id": "290a517c-9470-e663-775b-58766246fcb3",
      "module_name": "Accounts"
    }
  ],
  "result_count": 5,
  "next_offset": 5
}
```