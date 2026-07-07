# i2i-Academy-TestAutomation-1

This repository contains the Test Automation assignment developed as part of the i2i Systems Academy program. The primary objective of this project is to establish a solid foundation in software testing by implementing automated scripts for Web UI and API endpoints.

1. Web UI Automation (Selenium)
Automated the login process of the SauceDemo platform to simulate real user interactions.
Key Features: Navigates to the target URL, locates web elements (username, password, login button) using ID locators, inputs test credentials, and performs URL assertions to verify successful login.

        import org.openqa.selenium.By;
        import org.openqa.selenium.WebDriver;
        import org.openqa.selenium.WebElement;
        import org.openqa.selenium.chrome.ChromeDriver;
        import java.time.Duration;
        
            public class LoginAutomation {
                public static void main(String[] args) {
            
                    // Initialize the ChromeDriver. Selenium 4 manages the driver automatically.
                    WebDriver driver = new ChromeDriver();
            
                    // Set an implicit wait of 10 seconds to allow elements to load in the DOM.
                    driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
            
                    // Maximize the browser window for better visibility during the test execution.
                    driver.manage().window().maximize();
            
                    try {
                        // 1. Navigate to the SauceDemo login page
                        driver.get("https://www.saucedemo.com/");
            
                        // 2. Locate the necessary web elements (username, password, and login button) using their IDs
                        WebElement usernameField = driver.findElement(By.id("user-name"));
                        WebElement passwordField = driver.findElement(By.id("password"));
                        WebElement loginButton = driver.findElement(By.id("login-button"));
            
                        // 3. Input valid test credentials and trigger the login action
                        usernameField.sendKeys("standard_user");
                        passwordField.sendKeys("secret_sauce");
                        loginButton.click();
            
                        // 4. Assertion - Verify successful login by checking if the current URL matches the inventory page
                        String expectedUrl = "https://www.saucedemo.com/inventory.html";
                        String actualUrl = driver.getCurrentUrl();
            
                        if (actualUrl.equals(expectedUrl)) {
                            System.out.println("Successfully logged in to SauceDemo.");
                        }
                        else {
                            System.out.println("Unexpected URL. Current URL: " + actualUrl);
                        }
            
                    } finally {
                        // Close the browser and terminate the WebDriver session to free up system resources
                        driver.quit();
                    }
                }
            }



2. API Test Automation
GET Requests: Validates `200 OK` status codes, verifies that response times are under 2 seconds, and asserts specific data points within the JSON body.
POST Requests: Simulates user creation by sending a custom JSON payload and validates the `201 Created` status code along with response body assertions.
    
        import io.restassured.RestAssured;
        import io.restassured.http.ContentType;
        import io.restassured.response.Response;
        import static io.restassured.RestAssured.given;
        import static org.hamcrest.Matchers.*;
        
        public class APIautomationTest {
        
            public static void main(String[] args) {
        
                // Base URI updated to JSONPlaceholder (completely free, no API keys required)
                RestAssured.baseURI = "https://jsonplaceholder.typicode.com";
        
                System.out.println("--- Starting GET Request Test ---");
                testGetRequest();
        
                System.out.println("\n--- Starting POST Request Test ---");
                testPostRequest();
            }
        
            public static void testGetRequest() {
                // GET Request: Fetch the user with ID 2
                Response response = given()
                        .when()
                        .get("/users/2")
                        .then()
                        .statusCode(200) // Assertion 1: HTTP Status Code 200 OK
                        .time(lessThan(2000L)) // Assertion 2: Response time under 2 seconds
                        .body("id", equalTo(2)) // Assertion 3: Verify 'id' is 2
                        .body("name", equalTo("Ervin Howell")) // Assertion 4: Verify specific user name from the database
                        .extract().response();
        
                System.out.println("GET Test Passed! Response Body:");
                System.out.println(response.asPrettyString());
            }
        
            public static void testPostRequest() {
                // Your custom JSON payload for the POST Request
                String requestBody = "{\n" +
                        "  \"name\": \"esad\",\n" +
                        "  \"job\": \"engineer\"\n" +
                        "}";
        
                // POST Request: Create a new user
                Response response = given()
                        .contentType(ContentType.JSON)
                        .body(requestBody)
                        .when()
                        .post("/users")
                        .then()
                        .statusCode(201) // Assertion 1: HTTP Status Code 201 Created
                        .time(lessThan(2000L)) // Assertion 2: Response time under 2 seconds
                        .body("name", equalTo("esad")) // Assertion 3: Verify the custom name
                        .body("job", equalTo("engineer")) // Assertion 4: Verify the custom job
                        .extract().response();
        
                System.out.println("POST Test Passed! Response Body:");
                System.out.println(response.asPrettyString());
            }
        }
