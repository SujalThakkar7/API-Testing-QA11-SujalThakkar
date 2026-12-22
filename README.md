# API Testing Project – DummyJSON

## 1. Project Overview

This project is based on API testing of the DummyJSON website. The main objective is to check whether the APIs are working correctly and returning the expected responses.

Testing is performed using Postman and JavaScript.

## 2. Project Details

- **Name:** Sujal Thakkar
- **Course:** API Testing
- **Batch:** QA 11.0 – Aug26 DR704
- **Project:** DummyJSON API Testing

## 3. API Website

- **Website:** https://dummyjson.com/
- **Products API:** https://dummyjson.com/products
- **Authentication API:** https://dummyjson.com/auth/login

## 4. Tools Used

- **Postman:** To send API requests and verify responses.
- **JavaScript:** To write API test scripts (include this only if you have written scripts).
- **GitHub:** To store and manage project files.

## 5. HTTP Methods Tested

- **GET:** To retrieve product details.
- **POST:** To create a new product and perform user login.
- **PUT:** To update product details.
- **PATCH:** To partially update product details.
- **DELETE:** To delete a product.

## 6. Test Scenarios

1. Product Listing
2. Single Product Details
3. Product Creation and Updating
4. Product Deletion
5. User Authentication

## 7. Test Cases

A total of 25 test cases are prepared covering positive, negative and edge testing.

## 8. Project Structure

- **docs/** – Test plan, test scenarios, test cases and test results.
- **postman/** – Postman collection and environment template.
- **test-data/** – JSON test data and payloads.
- **reports/** – Test execution results and screenshots.

## 9. Environment Variables

- `base_url` – https://dummyjson.com
- `access_token` – Generated during login and used for authenticated requests.

**Note:** Actual access tokens and passwords are kept private and are not uploaded to GitHub.

## 10. Conclusion

This project helped me understand API testing using different HTTP methods. I practised sending API requests, checking response status codes, validating response data and testing authentication using Postman.
