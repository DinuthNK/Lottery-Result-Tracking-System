package lottery_new;

import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;
import java.util.List;

public class Lottery_New {

    public static void main(String[] args) {
        
        System.setProperty("webdriver.chrome.driver", "C:/drivers/chromedriver.exe");

      
        WebDriver driver = new ChromeDriver();

        try {
            System.out.println("Fetching Govisetha lottery results...");

     
            driver.get("https://www.nlb.lk/English/results/govisetha");

            
            Thread.sleep(3000);

          
            List<WebElement> rows = driver.findElements(By.cssSelector("table.w0.tbl tr"));

            for (WebElement row : rows) {
                List<WebElement> cols = row.findElements(By.tagName("td"));
                if (!cols.isEmpty()) {
                    StringBuilder sb = new StringBuilder();
                    for (WebElement col : cols) {
                        String text = col.getText().trim();
                        if (!text.isEmpty()) sb.append(text).append(" | ");
                    }
                    if (sb.length() > 0) {
                       
                        System.out.println(sb.substring(0, sb.length() - 3));
                    }
                }
            }

        } catch (Exception e) {
            e.printStackTrace();
        } finally {
           
            driver.quit();
        }
    }
}
