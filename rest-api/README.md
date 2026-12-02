This repo demonstrates the patterns and concepts for REST APIs from
https://omegapoint.se/defence-in-depth-secure-apis

The `products-api` project implements all defence layers, with tests in `tests/products-api-tests`:
1. Validate request
2. Validate token
3. Transform token
4. Validate input data
5. Validate permissions to perform operation
6. Validate permissions to access data
7. Domain Driven Security
8. Secrets

Note that tests in this repo aim to highlight that security is part of your domain and non-functional requirements. Thus we should identify requirements, test cases and add tests to prove that our defence layers work as expected, according to the simple access model requirement "All Product API endpoints require that a client shall only access products for a given market". 

In this repo we have added tests in two projects, one for unit tests with all dependencies mocked and the other for complete system tests where no dependencies are mocked. Larger projects would most likely require more structure and tests on different levels of integration. The important part is what kind of tests we added to verify step 2-6 in our model for secure APIs, this is not a complete test suite for a real-world product API.

Step 1 - This is validated by the webserver and infrastructure protection we use, this is not something we represent as tests in our application repo. We write tests for the code we own, even if the system tests we added implicitly will test some parts of step 1, we rely on the tests that the ASP.NET Core team does for Kestrel (validating correct http request format).

Step 2 - Verify token, is done using system tests on a running instance of the API (integrated with a token service).

Step 3 - Verify that we get the expected permission set (transform the access token), is done using unit tests for the Permission service.
Note that in a real world system this would often involve a database or external service, and then we would need integration tests as well.

Step 4 - Verify input data, is done using unit test for the ProductId domain type (together with unit test for the Products controller).

Step 5 - Verify access to the operation, is done using unit tests for the Product service (together with unit test for the Products controller).

Step 6 - Verify access to the data, is done using unit tests for the Product service (together with unit test for the Products controller).

Note that the unit tests for the Product service also verify the correct audit logging in order to assert requirements for accountability.

Also note that the system tests we added can be run against the production environment as well. It is important to continuously monitor the actual production environment, do health checks and detect any security misconfiguration in that environment (for example a public API endpoint).

Run all unit tests with

`dotnet test tests\products-api-tests\CompleteWithAllDefenceLayers.Test.csproj --filter "FullyQualifiedName~Unit"`

Run all system tests with

`dotnet test tests\products-api-tests\CompleteWithAllDefenceLayers.Test.csproj --filter "FullyQualifiedName~System"`

Note that for system tests the token service (at https://localhost:4000) and the API (at https://localhost:5000) need to be started.

Start with: `dotnet run --urls https://*:4000` and `dotnet run --urls https://*:5000`

For localhost, the .NET development certificate needs to be trusted, run
`dotnet dev-certs https --trust`