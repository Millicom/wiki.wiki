# Digital Roadmap API’s 2019

| Jira Description | Project| HN | PY | SV | CO | GT | BO |
|------------------|--------|----|----|----|----|----|----| 
|Home Get add-ons offers|[AMZ](https://github.com/Millicom/wiki/wiki/AMZ)|[AMZ-64](https://jira.tigo.com.hn/browse/AMZ-64)|[AMZ-62](https://jira.tigo.com.hn/browse/AMZ-62)|    |[AMZ-61](https://jira.tigo.com.hn/browse/AMZ-61)|    |    |

## Use Stories covered by this Use Case
* As a user I want to see the product list on my tigo shop app
* As a user I want to see my home add on products on my tigo web
* As a user I want to see if I qualify to [amazon](https://github.com/Millicom/wiki/wiki/AMZ) prime add on

# Open API
## Product Offering Qualification API - [TMF679](https://projects.tmforum.org/wiki/download/attachments/90514891/TMF679_Product_Offering_Qualification_Management_API_REST_Specification_R17.5.0.pdf?api=v2)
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

# Data Modeling
## Actors
1. Customer
2. BackOffice
3. Client Application
***
# Implementation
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


## Request
### Eligibility Option - Get Eligible Offers by Subscription Id (Product)
|URL|/api/eligibilities/eligibility-options|
|---|--------------------------------------|
|Method|POST|
|Input Parameters| **Parameters** <br/> * "recipe-id" = "subscription-add-ons" (mandatory) <br/> * "subscription-id": "string" (mandatory) (ID of the Main Product) <br/> * "filter-product-category-id": "string" (optional) (Not necessary to use as the recipe itself selects add-ons) <br/> **Headers** <br/> * "X-Channel" = "CSR" or "WEB_Tigo_com_co" (mandatory)|
|Output Parameters|* product-offering-id <br/> * product.characteristics|

* Request
|URL|/api/eligibilities/eligibility-options|   |
|---|--------------------------------------|---|
|Headers|Content-Type|application/vnd.api+json|
|       |X-Channel|CSR|
```json
{
    "data": {
        "attributes": {
            "parameters": {
            		"filter-product-category-id": "additional",
                    "subscription-id": "9a8fe07a-8ad0-427f-9eb0-510636029809"
            },
            "recipe-id": "subscription-add-ons"
        },
        "type": "eligibility-options"
    }
}

```

* Response
```json
{
    "data": {
        "type": "eligibility-options",
        "attributes": {
            "available-options": [
                {
                    "characteristics": {
                        "addon-status": "available"
                    },
                    "product-offering-id": "PO_Paquete_Avanzado"
                },
                {
                    "characteristics": {
                        "addon-status": "available"
                    },
                    "product-offering-id": "PO_Paquete_Intermedio"
                },
                {
                    "characteristics": {
                        "addon-status": "available"
                    },
                    "product-offering-id": "PO_Combo_Ultra"
                },
                {
                    "characteristics": {
                        "addon-status": "available"
                    },
                    "product-offering-id": "PO_Paquete_Basico"
                }
            ],
            "parameters": {
                "filter-product-category-id": "additional",
                "subscription-id": "9a8fe07a-8ad0-427f-9eb0-510636029809"
            },
            "recipe-id": "subscription-add-ons"
        },
        "meta": {}
    }
}
```
