## Sending an invoice
Finvoicer’s XML-API can be used to import invoices to Finvoicer from other systems.
The API receives the invoice data in XML format and returns either a response data on the
success of the save or possible errors.

### Authentication
To use the API, the customer must first contact Finvoicer to create their own encryption
keys.

### URL
`POST api.onecapital.fi/save_invoice.php`
	
### Request Form Data
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| id | integer | Customer’s Finvoicer customer number | Required |
| request | xml | Invoice in XML format | Required |
| checksum | string | SHA256 checksum for data validation | Optional |

### XML Elements

| Element | Description | Values | Default |
| --- | --- | --- | --- |
| __*request__ | Dispatch information. |
| request/id | Dispatch ID. For example, an order number to check whether an invoice has already been created for the order. |
| request/responsetype | Desired response format. | text, json, xml | text |
| __*request/payload__ |  Invoice information. |
| request/invoice_id | Invoice number if it is desired to use the same numbers as in the customer’s own system. If invoices/reminders are also made via Finvoicer’s user interface, there might be overlap with the numbers. | Number
|payload/reimburse_id | Reimbursable invoice id. | Number
| payload/reimburse_amount | Amount of partial credit. Excluded if the entire invoice is reimbursed or set as the total invoice amount. | Number
| __*payload/invoice_date__ | Invoice date. | yyyy-mm-dd |
| __*payload/duedays__ | Payment period in days. | Amount of days |
| payload/delivery_date | Delivery date. | yyyy-mm-dd |
| payload/refer_to | Customer reference displayed on the invoice – e.g. contact person. |
| payload/referred_from | Biller reference displayed on the invoice – e.g. contact person. |
| payload/language | Invoice language in ISO 3166-1 Alpha 2 format. | FI | FI |
| payload/allow_collection | Finvoicer may automatically handle the sending of reminders and, if necessary, collection. | 1, 0 | 0 |
| payload/override_allow_collection | The previous “allow_collection” is not used, but the customer-specific “Post-due date” value in the Finvoicer customer register is used. | 1, 0 | 0 |
| payload/cash_receipt | The invoice has been paid in cash. | 1, 0 | 0 |
| payload/reverse_vat | Reversed VAT. | 1, 0 | 0 |
| payload/interest_rate | Interest rate on the invoice. | Number | 8.0 |
| payload/confirmed | The invoice goes directly to open invoices and does not need to be confirmed separately in Finvoicer. | 1, 0 | 0 |
| payload/text | Free text displayed on the invoice. |
| __*payload/recipient__ | Payer’s information. Assign to the “type” attribute whether the payer is company or an individual; “organization” or “individual”. |
| recipient/customerid | Payer’s customer number. | Number | Next in order |
| recipient/person_id | Social security number of the individual. | Social security number |
| recipient/vat_id | Business ID of the company / association. | 1234567-8 |
| recipient/name | Customer’s name |
| __*recipient/address__ | Billing address |
| __*recipient/zip__ | ZIP code |
| __*recipient/city__ | City |
| recipient/country | Country |
| recipient/phone | Phone number |
| __*recipient/delivery__ | Shipping information. Assign to the “type” attribute, the invoice delivery method, “post”, “e-invoice” or “email”. For credit memos “none”. |
| delivery/email | Invoice sender email address. |
| delivery/address | E-invoice address | EDI identifier |
| delivery/intermediator | E-invoice intermediator ID, online service ID |
| delivery/department | Company department |
| delivery/contact | Company contact person |
| delivery/name_extension | Name specification of an individual |
| recipient/delivery_address | Delivery address |
| delivery_address/name | Recipient’s name |
| __*delivery_address/address__ | Delivery address |
| __*delivery_address/zip__ | ZIP code |
| __*delivery_address/city__ | City |
| delivery_address/country | Country |
| delivery_address/department | Company Department |
| delivery_address/contact | Company contact person |
| delivery_address/name_extension | Name specification of an individual |
| __*payload/items__ | Invoice items |
| items/item | Invoice item |
| item/code | Product code |
| item/name | Product/service name |
| item/subdescription | Additional information line below the name. |
| item/quantity | Product quantity | Number |
| item/unit | Unit | 3 characters |
| item/unit_price | Unit price Number |
| item/vat_rate | VAT rate Number 24 |
| item/discount_rate | Discount rate Number 0 |
| item/total | Invoice line total Number |
| payload/attachment | PDF or image attachment base64 encoded. |

### _Example Request_
```php
$customer_id = 10000;
$xml = file_get_contents('invoice.xml');
$key = ‘supersecret123’;
$checksum = hash('sha256', $customer_id.'&'.$xml.'&'.$key);

$data = array('id' => $customer_id, 'request' => $xml, 'checksum' => $checksum);
$options = array(
  'http' => array(
    'header' => "Content-type: application/x-www-form-urlencoded\r\n",
    'method' => 'POST',
    'content' => http_build_query($data),
  ),
);
file_get_contents('api.onecapital.fi/save_invoice.php', false,
stream_context_create($options));
```


### _Example of invoice XML_
```xml
<?xml version="1.0" encoding="utf-8"?>
<request>
  <id>123456</id>
  <responsetype>json</responsetype>
  <payload type="invoice">
    <invoice_date>2013-10-30</invoice_date>
    <duedays>14</duedays>
    <refer_to>your reference</refer_to>
    <referred_from>our reference</referred_from>
    <language>fi</language>
    <allow_collection>1</allow_collection>
    <cash_receipt>0</cash_receipt>
    <reverse_vat>0</reverse_vat>
    <interest_rate>8.0</interest_rate>
    <text>
      Invoice’s free text field
    </text>
    <recipient type="organization">
      <customerid>150</customerid>
      <person_id>123456-123a</person_id>
      <name>Example Store Oy</name>
      <address>Example street 5</address>
      <zip>20240</zip>
      <city>Turku</city>
      <country>FI</country>
      <delivery type="email">
        <email>john@examplestore.fi</email>
        <department>Administration</department>
        <contact>John Doe</contact>
      </delivery>
        Finvoicer Group Oy | 22727454-4 | 020 734 9260
        Ajurinkatu 2, 20100 Turku
      <delivery_address>
        <name>Example store Oy</name>
        <address>Example street 7</address>
        <zip>20240</zip>
        <city>Turku</city>
        <country>FI</country>
        <department>Warehouse</department>
        <contact>Joe Bloggs</contact>
      </delivery_address>
    </recipient>
    <items>
      <item>
        <code>101</code>
        <name>Product A</name>
        <quantity>5</quantity>
        <unit>PCS</unit>
        <unit_price>12.5</unit_price>
        <vat_rate>24.0</vat_rate>
        <discount_rate>0</discount_rate>
        <total>77.5</total>
      </item>
      <item>
        <code>102</code>
        <name>Service B</name>
        <quantity>1</quantity>
        <unit>h</unit>
        <unit_price>25</unit_price>
        <vat_rate>24.0</vat_rate>
        <discount_rate>10</discount_rate>
        <total>27.9</total>
      </item>
    </items>
  </payload>
</request>
``````

### Response Parameters
| Parameter |   Type  |
| --- | --- |
| 0 | Success - the invoice was saved to Finvoicer. |
| 1-999 | General information |
| 1000-1999 | Warnings |
| 2000-2999 | Errors – saving invoice was unsuccessful. |
| request_id | Dispatch ID provided. |
| invoice_id |The number of the saved invoice. |


### _Example Response_
```json
{
  "request_id":"123abc",
  "invoice_id":"10022",
  "result":[
    {"code":1000,"desc":"Vastaanottajan nimi puuttuu"},
    {"code":1001,"desc":"Y-tunnus on väärässä muodossa"},
    {"code":0,"desc":"OK"}
  ]
}
``````
