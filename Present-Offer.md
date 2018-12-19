## Digital Roadmap API’s 2019

| Jira Description | Project| HN | PY | SV | CO | GT | BO |
|------------------|--------|----|----|----|----|----|----| 
|Home Get add-ons offers|[AMZ](https://github.com/Millicom/wiki/wiki/AMZ)|[AMZ-64](https://jira.tigo.com.hn/browse/AMZ-64)|[AMZ-62](https://jira.tigo.com.hn/browse/AMZ-62)|    |[AMZ-61](https://jira.tigo.com.hn/browse/AMZ-61)|    |    |

### Use Stories covered by this Use Case
* As a user I want to see the product list on my tigo shop app
* As a user I want to see my home add on products on my tigo web
* As a user I want to see if I qualify to [amazon](https://github.com/Millicom/wiki/wiki/AMZ) prime add on

## Open API
### Product Offering Qualification API - [TMF679](https://projects.tmforum.org/wiki/download/attachments/90514891/TMF679_Product_Offering_Qualification_Management_API_REST_Specification_R17.5.0.pdf?api=v2)
Product Offering Qualification API is one of Pre-Ordering Management API Family. 
Product Offering Qualification API goal is to provide Product Offering commercial eligibility. 
This API allows to:
* request a specific productOffering eligibility
* look for productOffering eligibles (ot not) from a product category
* look for productOffering eligibles (or not) from a productspec description.

Because the API allows describing product from the inventory, it is also possible to use it to retrieve productOffering available to complete existing product.
In the request, the following attributes could/must be filled:
* productOffering, or productSpec, or productCategory will be indicated (at least one is mandatory),
* relatedParty, for which the qualification must be done
* place,(where the customer wants his productOffering)
* channel, (sale channel of the current interaction where to make the qulification)
* expected activation date,

In the response, the API will provide qualification result but also:
* Eligibility unavailability reason (if any)
* Alternate product Offering proposal (if any)

Product Offering Qualification API could be used:
* ...Before Shopping Cart or Product Order API
* ...After recommendation API to filtering result(s).

## Data Modeling
### Actors
1. Customer
2. BackOffice
3. Client Application
***
## Implementation
|Project|Comments|
|-------|--------|
|MICCO - R0|[Present-Offer-R0](https://extranet.qvantel.com/display/MS/.TigoUNE+Use+Case+-+Present+Offer+v1.0)||
|MICCO - R0 - Detail Design|[Present-Offer-R0-Detail-Design](https://extranet.qvantel.com/display/MS/.R0-TigoCO-Present+Offer-Detailed+Design+v1.0)||
|MICCO - R1|[Present-Offer-R1](https://extranet.qvantel.com/display/MS/.Present+Offer+-+R1+v1.0)||
|MICBO - R1 - MASTER|[Present-Offer-R1-MASTER](https://extranet.qvantel.com/display/MS/MASTER+UC+Present+Offer)||
|MICBO - R1|[Present-Offer-R1](https://extranet.qvantel.com/display/MS/.Present+Offer+-+Use+Case+Specifications+v1.0)||

|   |Product Catalog|
|---|---------------|
|MICCO|[MICCO-Product-Catalog](https://extranet.qvantel.com/display/MS/.MICCO+Product+Catalog+v1.0)|
|MICBO|[MICBO-Product-Catalog](https://extranet.qvantel.com/display/MS/.PC+Design+v1.0)|

|Postman Collection|
|------------------|
|[MICCO](https://extranet.qvantel.com/display/MS/.TigoCO-bssapi-json+requests+v1.0#id-.TigoCO-bssapi-jsonrequestsv1.0-1.4PresentOffer)|


### Request
Retrieve all the available offers based on MSISDN. # MSISDN number = 358425339972
  
***This API is currently under design phase. The exact recipe-id and parameters are subject to change.***
```json  
POST /api/eligibilities/eligibility-options

{
  "data":{
    "attributes":
    {
      "recipe-id":"subscription-type-change",
      "parameters":
      {
        "msisdn":"358425339972"
      }
    },
    "type":"eligibility-options"
  }
}
```

### Response
```json
{
  "data": {
    "type": "eligibility-options",
    "attributes": {
      "options-content": [{
        "characteristics": {
          "subscription-name": "Postpaid SUPERB Plan",
          "subscription-type-change-info": "downgrade, additional costs might occur."
        },
        "product-offering-id": "superb-sub-po"
      }, {
        "characteristics": {
          "subscription-name": "Postpaid BASIC Plan",
          "subscription-type-change-info": "downgrade, additional costs might occur."
        },
        "product-offering-id": "basic-sub-po"
      }, {
        "characteristics": {
          "subscription-name": "Prepaid TALK Plan",
          "subscription-type-change-info": "upgrade, additional costs might occur."
        },
        "product-offering-id": "talk-sub-po"
      }, {
        "characteristics": {
          "subscription-name": "Music Steaming + ZennHajzer",
          "subscription-type-change-info": "upgrade, additional costs might occur."
        },
        "product-offering-id": "music-bundle-po"
      }, {
        "characteristics": {
          "subscription-name": "Prepaid SURF Plan",
          "subscription-type-change-info": "upgrade, additional costs might occur."
        },
        "product-offering-id": "surf-sub-po"
      }],
      "parameters": {
        "msisdn": "0123006349"
      },
      "recipe-id": "subscription-type-change"
    },
    "meta": {}
  }
}
```