package selenium;

import java.io.FileInputStream;
import java.io.IOException;
import java.util.Properties;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.WindowType;
import org.testng.annotations.AfterClass;
import org.testng.annotations.BeforeClass;
import org.testng.annotations.Test;

public class AutomationWebPage {

    private WebDriver driver;
    private Properties prop;

    @BeforeClass
    public void setUp() throws IOException {
    	  
        prop = new Properties();
        FileInputStream fis = new FileInputStream("C:\\Users\\sai.kalyan\\Desktop\\Testingwebsite\\selenium\\name.properties");
        prop.load(fis);
        driver = WebDriverManager.getDriver();
       
        //System.out.println(str);
        driver.get(prop.getProperty("url1"));
        String str = driver.getWindowHandle();
        driver.manage().window().maximize();
        driver.switchTo().newWindow(WindowType.TAB);
        driver.get(prop.getProperty("url2"));
        driver.switchTo().window(str);
        
      
    }

    @Test(priority = 1)
    public void fillPersonalInfo() {
        WebElement first = driver.findElement(By.name("vfb-5"));
        first.sendKeys(prop.getProperty("firstname"));

        WebElement last = driver.findElement(By.name("vfb-7"));
        last.sendKeys(prop.getProperty("lastname"));

        WebElement date = driver.findElement(By.name("vfb-31"));
        date.click();

        WebElement gender = driver.findElement(By.id("vfb-20-0"));
        gender.click();
    }

    @Test(priority = 2)
    public void selectCountry() {
        WebElement comboBox = driver.findElement(By.xpath("//span[@role='combobox']"));
        comboBox.click();

        WebElement searchInput = driver.findElement(By.xpath("//input[@type='search']"));
        searchInput.sendKeys(prop.getProperty("country"));

        WebElement option = driver.findElement(By.xpath("//li[@role='option']"));
        option.click();
    }

    @Test(priority = 3)
    public void fillAddressDetails() {
        WebElement address1 = driver.findElement(By.id("vfb-13-address"));
        address1.sendKeys(prop.getProperty("address1"));

        WebElement address2 = driver.findElement(By.name("vfb-13[address-2]"));
        address2.sendKeys(prop.getProperty("address2"));

        WebElement zip = driver.findElement(By.id("vfb-13-zip"));
        zip.sendKeys(prop.getProperty("zip"));
    }

    @Test(priority = 4)
    public void fillContactInfo() {
        WebElement email = driver.findElement(By.name("vfb-14"));
        email.sendKeys(prop.getProperty("email"));

        WebElement phoneNumber = driver.findElement(By.name("vfb-19"));
        phoneNumber.sendKeys(prop.getProperty("phone"));
    }

    @Test(priority = 5)
    public void fillCommentsAndVerification() {
        WebElement message = driver.findElement(By.name("vfb-23"));
        message.sendKeys(prop.getProperty("comments"));

        WebElement verification = driver.findElement(By.name("vfb-3"));
        verification.sendKeys(prop.getProperty("verification"));
    }

    @Test(priority = 6)
    public void submitForm() throws InterruptedException {
    	Thread.sleep(2000);
        WebElement submitButton = driver.findElement(By.name("vfb-submit"));
        submitButton.click();
    }

//    @AfterClass
//    public void tearDown() {
//        WebDriverManager.quitDriver();
//    }
}
