
# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** KAING Sophea
- **Student ID:** e20220329
- **Learner Lab user name:** voclabs/user5619312=KAING_SOPHEA
- **Date completed:** 15/12/2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

**1. Apple / Red and Apple / Green are two separate items. Why does DynamoDB accept two items with the same Name?**

DynamoDB accepts them because the primary key consists of two attributes: Name (partition key) and Color (sort key). Therefore, Apple/Red and Apple/Green have different primary keys.

**2. Your API's GET method sends a POST request to DynamoDB. Explain why.**

Because DynamoDB uses the HTTP POST method to perform API actions such as GetItem. API Gateway receives a GET request from the user but sends a POST request to DynamoDB to retrieve the item.

**3. What does a mapping template do? Use your GET template as the example: where does each value come from?**

A mapping template converts the incoming API request into the JSON format required by DynamoDB.

- TableName comes from the fixed value Fruits.
- Name comes from the URL path parameter {name}.
- Color comes from the URL query string parameter color.

The template converts these values into the format required by DynamoDB's GetItem action.

**4. What happened when you called GET /fruit/Apple without the color parameter? Why?**

The API Gateway returns a Bad Request error (HTTP 400) because the color query string parameter is required in the Method Request configuration. Without this parameter, the API cannot identify the complete primary key needed to retrieve the fruit.

**5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.**

- Advantage: It reduces infrastructure complexity because no server or Lambda function is needed. This can reduce maintenance and cost.
- Limit: It is less flexible for complex business logic because requests are handled directly through API Gateway mapping templates and DynamoDB operations.

---

## Problems and how I solved them

I encountered an invalid mapping expression error when configuring the GET method because the path parameter name was not correctly configured. I checked the resource structure and corrected the path parameter configuration before saving the integration request.

## AI note

I used ChatGPT to help understand the API Gateway configuration and troubleshoot the invalid mapping expression error. I checked the suggested configuration against the AWS Console and tested the API.

## Clean up

- FruitsAPI deleted.
- Fruits table deleted.
