# Picture the scenario
Our Product team has identified a need among our customers.

They are unable to filter the data set we provide them very easily. Additionally, they are not able to localise the data.

# Requirements
We would like you to build a new service which exposes an API endpoint to retrieve the data from an existing internal service using API Key authentication. The response should be filtered based on the API request. The data should be returned in the specified locale based on the request.

# What we expect from you
* Spend approximately 3-6 hours on the test
* We are not expecting you to go above and beyond to complete the test
  * You will not be penalised for not finishing provided you include in your repository a statement of what you would have done and can substantiate that in the next stage of the interview
* Use any preferred language(s) and framework(s) of your choice
  * Be comfortable so you can showcase the best of your abilities
* Use a git repository if possible
  * We ask that you make use of more than 1 commit
  * Send us a link to your private repository (add `frana-resilient` as a collaborator) or send a zipped-up copy of your whole local repository. Providing both is helpful to get around any access issues.
* The application should run and all tests should pass
* Provide a readme with details on how to build & run the service
* You will be asked to talk us through your test and the choices you made when tackling it if you pass
  * Be sure to keep notes to help you remember
* Reasonable use of AI is fine, however please clearly state where and in which capacity you used AI for your solution
* Feel free to ask any further clarification questions
  * Email: <a href="mailto:f.rana@smartnumbers.com" target="_blank">f.rana@smartnumbers.com</a>

# New Services API Specification
# Filter data endpoint
`HTTP POST`
`API KEY AUTHENTICATION`  
The endpoint should be available on port `9007` with the path `/{your-initials}/filtered-data`  
Eg: `http://localhost:9007/aa/filtered-data`

## Endpoint Authentication
Expect an `X-API-KEY` header where the value is the requestor's (the customer) API key

We will assume that a production version of your service would have a working authentication layer. For time efficiency in this test, you do not need to verify the API key.  

## Testing 
* Use your initials (lowercase and no punctuation), the current year (4 digits) and current month (2 digits) as your API key.  
* We will use the same key when testing your application so be sure to provide us with the key you used.  

# Request Definition
Content Type: `application/json`
| Field Name | Type | Definition | 
| --- | --- | --- |
| filter | string. optional. | Filter based on allowed filter types: [none, risky-calls] |
| timezone | string. optional. | Desired timezone for the output time data. Timezone in RFC 822 format. |

# Response Definition
Content Type: `application/json`   
Returned as an array containing the following structure  
| Field Name | Type | Definition | 
| --- | --- | --- |
| id | string | Identifies the call |
| startTime | string | The time the call started. Timestamp in RFC 3339 format |
| endTime | string | The time the call ended. Timestamp in RFC 3339 format. |
| risky | boolean | Indicates if we indicated the call is likely risky. |
| trusted | boolean | Indicates if the customer trusts the call. |
| score | float | Scores the call on the risk scale. Positive floating point number to 1 decimal place. |

***

# Call Data Service
> This represents the internal service owned by Smartnumbers.  
> It provides customer call record data. Customers are authenticated and authorization is deteremined by their API key.  
> https://archimedes-team-test.smartnumbers-dev.com/call/data  
> You need to integrate according to this specification

## Endpoint Authentication
Provide an `X-API-KEY` header with the provided API key as the value

# Get Call Data Request Definition
Method: `POST`
Content Type: `application/json`
| Field Name | Type | Definition | 
| --- | --- | --- |
| source | string | Identifies the requestor |

# Get Call Data Response Definition
Relevant for 200 HTTP responses   
Content Type: `application/json`  
Returned as an array containing the following structure  
| Field Name | Type | Definition | 
| --- | --- | --- |
| callId | string | Identifies the call |
| startTimestamp | string | The time the call started. UTC timestamp in RFC 3339 format |
| endTimestamp | string | The time the call ended. UTC timestamp in RFC 3339 format. |
| isRisky | boolean. optional | Indicates if we indicated the call is likely risky. |
| isTrusted | boolean. optional | Indicates if the customer trusts the call. |
| preciseScore | float | Scores the call on the risk scale. Positive floating point number to 3 decimal places. |

## Failure Response Definition
Relevant for all other HTTP responses  
Content Type: `application/json`
| Field Name | Type | Definition | 
| --- | --- | --- |
| requestId | string | Identifies the request to the service |
| error | string | Reason for failure |