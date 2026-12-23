catalog service
port 8081
https://github.com/DanielMaku/CICDorderservicelab1.git

https://dbfiddle.uk/uud7mByd


mock creates a fake object for a normal unit test with no Spring involved
while mockitobean creates a fake and puts it into spring as a bean so it replaces the real product service in the controller test.

because product service uses both ProductRepository and CategoryRepository so both need to be faked to control what they return without using the real database.

Because 200 means the request worked it doesnt prove the right products or JSON were returned so the endpoint could return wrong data and still pass.

To prove that when the category doesnt exist no product actually gets saved to the database.

No because the repositories are mocked so the real JPQL query never runs. jpa integration test
