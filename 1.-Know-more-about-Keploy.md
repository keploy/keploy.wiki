## What is Keploy?
Keploy is a 100% open source platform that contributes towards making e2e testing easy for developers by eliminating the need for writing test-cases and data mocks. It record test cases by capturing all network calls for an API request and replaying them later during testing. Mocks are automatically generated with the actual request/responses. <br> <br>
![image](https://user-images.githubusercontent.com/74777863/201527782-237dabbf-8548-48cd-b24d-989e97c52d66.gif)
## Why Keploy?
### 1. Automatic Mock Mutation
Gone are the days where we used to spend hours writing mocks. Keploy understands the exact API calls and the correct response to reply with, including dynamic elements. So if you're using any external service like Databases, third party vendors, cloud services, etc. Keploy will automatically mock their response hence eliminating need for external dependencies. Cut down on flaky tests with stable, repeatable environments. <br> <br>
![image](https://user-images.githubusercontent.com/74777863/201480695-b1447e03-ff29-46a1-982f-699dbdaba765.gif)
### 2. Convert API calls from anywhere to Test-Case
Keploy captures all the API calls and subsequent network traffic served by the application. You can use any existing API management tools like [Postman](https://www.postman.com/), [Hoppscotch](https://hoppscotch.io/), [Curl](https://curl.se/) to generate test-case. Keploy automatically compares test-cases generated from previously collected traffic against updated behavior of your application, and brings any differences to your attention. <br> <br>
![image](https://user-images.githubusercontent.com/74777863/201482100-b98b41fc-d60d-4aa7-9793-261b16bcd448.gif)
### 3. Integrates with DevTools
Keploy seamlessly integrates with devtools (VSCode, Jetbrains) and unit testing libraries( java-junit, go-gotest, py-pytest) without writing much code. <br> <br>
![](https://user-images.githubusercontent.com/74777863/201482480-99750b85-b6f3-4a11-8c9b-ee6c3da3b139.gif)
### 4. Accurate Noise Detection
Keploy identifies [noisy fields](https://docs.keploy.io/docs/concepts/general-glossary#3-noisy-field) in the responses accurately like (timestamps, random values) to ensure high quality tests. As the application serves the API, Keploy re-run that API request with the captured dependency mocks. <br> <br>
![image](https://github.com/keploy/keploy/assets/121167506/6477303d-e797-47b9-9680-e9c2730ba6ec)
