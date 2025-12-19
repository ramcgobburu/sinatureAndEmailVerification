# Technical Implementation Guide: Hybrid PDF Automation Approach

## Prerequisites

- Selenium WebDriver with Java
- Maven or Gradle project setup
- Java 8 or higher

---

## Step 1: Email Automation Setup

### Option A: Mailosaur (Recommended)

#### 1.1 Add Dependency (Maven)

```xml
<dependency>
    <groupId>com.mailosaur</groupId>
    <artifactId>mailosaur-java</artifactId>
    <version>8.0.0</version>
</dependency>
```

#### 1.2 Configuration

```java
// In your test configuration file
public class EmailConfig {
    private static final String API_KEY = "YOUR_MAILOSAUR_API_KEY";
    private static final String SERVER_ID = "YOUR_SERVER_ID";
    
    public static MailosaurClient getClient() {
        return new MailosaurClient(API_KEY);
    }
    
    public static String getServerId() {
        return SERVER_ID;
    }
}
```

#### 1.3 Email Helper Class

```java
package com.automation.email;

import com.mailosaur.MailosaurClient;
import com.mailosaur.models.*;
import java.util.List;

public class EmailHelper {
    private MailosaurClient client;
    private String serverId;
    
    public EmailHelper(String apiKey, String serverId) {
        this.client = new MailosaurClient(apiKey);
        this.serverId = serverId;
    }
    
    /**
     * Generate a test email address
     */
    public String generateTestEmail() {
        return String.format("%s@%s.mailosaur.net", 
            java.util.UUID.randomUUID().toString(), serverId);
    }
    
    /**
     * Wait for email and return message
     */
    public Message waitForEmail(String testEmailAddress, String subject, int timeoutSeconds) {
        SearchCriteria criteria = new SearchCriteria();
        criteria.setSentTo(testEmailAddress);
        criteria.setSubject(subject);
        
        Message message = client.messages().get(serverId, criteria);
        
        // Wait with retry logic
        long endTime = System.currentTimeMillis() + (timeoutSeconds * 1000);
        while (System.currentTimeMillis() < endTime) {
            try {
                message = client.messages().get(serverId, criteria);
                if (message != null) {
                    return message;
                }
            } catch (Exception e) {
                // Email not found yet, continue waiting
            }
            try {
                Thread.sleep(2000); // Wait 2 seconds before retry
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
        throw new RuntimeException("Email not received within " + timeoutSeconds + " seconds");
    }
    
    /**
     * Download PDF attachment from email
     */
    public byte[] downloadPdfAttachment(Message message) {
        List<Attachment> attachments = message.attachments();
        
        for (Attachment attachment : attachments) {
            if (attachment.fileName().endsWith(".pdf")) {
                return client.files().getAttachment(attachment.id());
            }
        }
        throw new RuntimeException("No PDF attachment found in email");
    }
    
    /**
     * Save PDF to file system
     */
    public String savePdfToFile(byte[] pdfBytes, String fileName) throws IOException {
        String filePath = System.getProperty("user.dir") + "/downloads/" + fileName;
        File file = new File(filePath);
        file.getParentFile().mkdirs();
        
        try (FileOutputStream fos = new FileOutputStream(file)) {
            fos.write(pdfBytes);
        }
        return filePath;
    }
}
```

---

## Step 2: PDF Processing Setup

### 2.1 Add Apache PDFBox Dependency

```xml
<dependency>
    <groupId>org.apache.pdfbox</groupId>
    <artifactId>pdfbox</artifactId>
    <version>3.0.0</version>
</dependency>
```

### 2.2 PDF Validation Helper Class

```java
package com.automation.pdf;

import org.apache.pdfbox.pdmodel.PDDocument;
import org.apache.pdfbox.text.PDFTextStripper;
import org.apache.pdfbox.Loader;
import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

public class PdfValidator {
    
    /**
     * Extract all text from PDF
     */
    public String extractText(String pdfPath) throws IOException {
        try (PDDocument document = Loader.loadPDF(new File(pdfPath))) {
            PDFTextStripper stripper = new PDFTextStripper();
            return stripper.getText(document);
        }
    }
    
    /**
     * Extract text from specific page
     */
    public String extractTextFromPage(String pdfPath, int pageNumber) throws IOException {
        try (PDDocument document = Loader.loadPDF(new File(pdfPath))) {
            PDFTextStripper stripper = new PDFTextStripper();
            stripper.setStartPage(pageNumber);
            stripper.setEndPage(pageNumber);
            return stripper.getText(document);
        }
    }
    
    /**
     * Validate text content exists in PDF
     */
    public boolean validateTextExists(String pdfPath, String expectedText) throws IOException {
        String pdfText = extractText(pdfPath);
        return pdfText.contains(expectedText);
    }
    
    /**
     * Get text coordinates (for alignment validation)
     */
    public List<TextPosition> getTextPositions(String pdfPath, int pageNumber) throws IOException {
        List<TextPosition> positions = new ArrayList<>();
        
        try (PDDocument document = Loader.loadPDF(new File(pdfPath))) {
            PDFTextStripper stripper = new PDFTextStripper() {
                @Override
                protected void writeString(String string, List<TextPosition> textPositions) {
                    for (TextPosition text : textPositions) {
                        positions.add(new TextPosition(
                            text.getX(),
                            text.getY(),
                            text.getWidth(),
                            text.getHeight(),
                            text.getUnicode()
                        ));
                    }
                }
            };
            stripper.setStartPage(pageNumber);
            stripper.setEndPage(pageNumber);
            stripper.getText(document);
        }
        return positions;
    }
    
    /**
     * Validate text alignment (left, center, right)
     */
    public boolean validateTextAlignment(String pdfPath, int pageNumber, 
                                        String text, String alignment, 
                                        double tolerance) throws IOException {
        List<TextPosition> positions = getTextPositions(pdfPath, pageNumber);
        
        for (TextPosition pos : positions) {
            if (pos.getText().contains(text)) {
                double x = pos.getX();
                double pageWidth = getPageWidth(pdfPath, pageNumber);
                
                switch (alignment.toLowerCase()) {
                    case "left":
                        return x < tolerance;
                    case "right":
                        return (x + pos.getWidth()) > (pageWidth - tolerance);
                    case "center":
                        double centerX = pageWidth / 2;
                        return Math.abs((x + pos.getWidth() / 2) - centerX) < tolerance;
                    default:
                        return false;
                }
            }
        }
        return false;
    }
    
    private double getPageWidth(String pdfPath, int pageNumber) throws IOException {
        try (PDDocument document = Loader.loadPDF(new File(pdfPath))) {
            return document.getPage(pageNumber - 1).getMediaBox().getWidth();
        }
    }
    
    /**
     * Simple TextPosition class
     */
    public static class TextPosition {
        private double x, y, width, height;
        private String text;
        
        public TextPosition(double x, double y, double width, double height, String text) {
            this.x = x;
            this.y = y;
            this.width = width;
            this.height = height;
            this.text = text;
        }
        
        // Getters
        public double getX() { return x; }
        public double getY() { return y; }
        public double getWidth() { return width; }
        public double getHeight() { return height; }
        public String getText() { return text; }
    }
    
    /**
     * Extract signature information (basic)
     */
    public boolean hasDigitalSignature(String pdfPath) throws IOException {
        try (PDDocument document = Loader.loadPDF(new File(pdfPath))) {
            // Check if document has signature dictionary
            // Note: Full signature validation requires additional logic
            return document.getSignatureDictionaries().size() > 0;
        }
    }
}
```

---

## Step 3: Test Framework Integration

### 3.1 Base Test Class

```java
package com.automation.tests;

import com.automation.email.EmailHelper;
import com.automation.pdf.PdfValidator;
import org.openqa.selenium.WebDriver;
import org.testng.annotations.BeforeMethod;
import org.testng.annotations.AfterMethod;
import java.io.File;

public class BasePdfTest {
    protected WebDriver driver;
    protected EmailHelper emailHelper;
    protected PdfValidator pdfValidator;
    protected String testEmail;
    
    @BeforeMethod
    public void setUp() {
        // Initialize WebDriver (your existing setup)
        // driver = new ChromeDriver();
        
        // Initialize email helper
        emailHelper = new EmailHelper(
            EmailConfig.getApiKey(),
            EmailConfig.getServerId()
        );
        
        // Generate test email address
        testEmail = emailHelper.generateTestEmail();
        
        // Initialize PDF validator
        pdfValidator = new PdfValidator();
        
        // Create downloads directory
        new File(System.getProperty("user.dir") + "/downloads").mkdirs();
    }
    
    @AfterMethod
    public void tearDown() {
        if (driver != null) {
            driver.quit();
        }
    }
    
    /**
     * Helper method to extract PDF from email and validate
     */
    protected String extractPdfFromEmail(String emailSubject) {
        try {
            // Wait for email
            Message message = emailHelper.waitForEmail(testEmail, emailSubject, 60);
            
            // Download PDF attachment
            byte[] pdfBytes = emailHelper.downloadPdfAttachment(message);
            
            // Save to file system
            String fileName = "test_" + System.currentTimeMillis() + ".pdf";
            return emailHelper.savePdfToFile(pdfBytes, fileName);
        } catch (Exception e) {
            throw new RuntimeException("Failed to extract PDF from email", e);
        }
    }
}
```

### 3.2 Sample Test Case

```java
package com.automation.tests;

import org.testng.Assert;
import org.testng.annotations.Test;
import java.io.IOException;

public class PdfPreviewTest extends BasePdfTest {
    
    @Test
    public void testPdfContentAndBasicAlignment() throws IOException {
        // Step 1: Navigate to application and trigger PDF generation
        driver.get("https://your-app.com/generate-pdf");
        driver.findElement(By.id("generatePdfButton")).click();
        
        // Step 2: Enter test email address (generated in setUp)
        driver.findElement(By.id("emailInput")).sendKeys(testEmail);
        driver.findElement(By.id("sendButton")).click();
        
        // Step 3: Extract PDF from email
        String pdfPath = extractPdfFromEmail("Your PDF Document");
        
        // Step 4: Validate content
        Assert.assertTrue(
            pdfValidator.validateTextExists(pdfPath, "Expected Content"),
            "Expected text not found in PDF"
        );
        
        // Step 5: Validate basic alignment (if applicable)
        Assert.assertTrue(
            pdfValidator.validateTextAlignment(pdfPath, 1, "Header Text", "center", 50),
            "Text alignment validation failed"
        );
        
        // Step 6: Check if digital signature exists (basic check)
        boolean hasSignature = pdfValidator.hasDigitalSignature(pdfPath);
        
        // Step 7: Generate report for manual verification
        generateVerificationReport(pdfPath, hasSignature);
        
        // Note: Digital signature visual validation and font validation 
        // should be done manually as per hybrid approach
    }
    
    /**
     * Generate report highlighting areas for manual verification
     */
    private void generateVerificationReport(String pdfPath, boolean hasSignature) {
        // Create report with PDF path, screenshots, and checklist
        // This helps streamline manual verification process
        System.out.println("PDF saved at: " + pdfPath);
        System.out.println("Digital signature present: " + hasSignature);
        System.out.println("MANUAL VERIFICATION REQUIRED:");
        System.out.println("  - Digital signature visual appearance");
        System.out.println("  - Font family, size, styling");
        System.out.println("  - Pixel-perfect alignment");
    }
}
```

---

## Step 4: TestNG Configuration

### 4.1 TestNG XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
<suite name="PDF Automation Suite">
    <test name="PDF Preview Tests">
        <classes>
            <class name="com.automation.tests.PdfPreviewTest"/>
        </classes>
    </test>
</suite>
```

---

## Step 5: Configuration Management

### 5.1 config.properties

```properties
# Email Configuration
mailosaur.api.key=YOUR_API_KEY
mailosaur.server.id=YOUR_SERVER_ID

# Application URLs
app.base.url=https://your-app.com
app.pdf.endpoint=/generate-pdf

# Test Data
test.timeout.seconds=60
pdf.download.path=./downloads

# Alignment Validation
alignment.tolerance.pixels=50
```

### 5.2 Configuration Reader

```java
package com.automation.config;

import java.io.FileInputStream;
import java.io.IOException;
import java.util.Properties;

public class ConfigReader {
    private static Properties properties;
    
    static {
        properties = new Properties();
        try {
            FileInputStream file = new FileInputStream("config.properties");
            properties.load(file);
        } catch (IOException e) {
            throw new RuntimeException("Failed to load config.properties", e);
        }
    }
    
    public static String getProperty(String key) {
        return properties.getProperty(key);
    }
}
```

---

## Step 6: Reporting Enhancement

### 6.1 Enhanced Reporting (ExtentReports example)

```xml
<!-- Add to pom.xml -->
<dependency>
    <groupId>com.aventstack</groupId>
    <artifactId>extentreports</artifactId>
    <version>5.0.9</version>
</dependency>
```

```java
// In your test
ExtentReports extent = new ExtentReports();
ExtentTest test = extent.createTest("PDF Preview Test");

test.info("PDF extracted from email: " + pdfPath);
test.pass("Content validation passed");

if (hasSignature) {
    test.warning("Digital signature detected - Manual verification required");
}

// Attach PDF screenshot or reference
test.addScreenCaptureFromPath(pdfPath);

extent.flush();
```

---

## Step 7: Best Practices

### 7.1 Error Handling

```java
public class PdfValidationException extends Exception {
    public PdfValidationException(String message) {
        super(message);
    }
}

// Usage
try {
    pdfValidator.validateTextExists(pdfPath, expectedText);
} catch (IOException e) {
    throw new PdfValidationException("Failed to read PDF: " + e.getMessage());
}
```

### 7.2 Retry Logic

```java
public boolean retryPdfValidation(String pdfPath, String expectedText, int maxRetries) {
    for (int i = 0; i < maxRetries; i++) {
        try {
            if (pdfValidator.validateTextExists(pdfPath, expectedText)) {
                return true;
            }
        } catch (IOException e) {
            // Log error
        }
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
    return false;
}
```

### 7.3 Cleanup

```java
@AfterMethod
public void cleanup() {
    // Delete downloaded PDFs after test
    File downloadsDir = new File("./downloads");
    if (downloadsDir.exists()) {
        File[] files = downloadsDir.listFiles();
        if (files != null) {
            for (File file : files) {
                if (file.getName().endsWith(".pdf")) {
                    file.delete();
                }
            }
        }
    }
}
```

---

## Step 8: Manual Verification Checklist

Create a checklist document for manual verification:

```markdown
# Manual Verification Checklist for PDF Testcases

## Testcase: [Testcase Name]
- PDF Path: [path]
- Email: [email address]

## Automated Validations (✅ Completed)
- [x] Content/Values validated
- [x] Basic alignment checked
- [x] PDF extracted from email

## Manual Validations Required
- [ ] Digital signature visual appearance
- [ ] Digital signature trust chain
- [ ] Font family matches specification
- [ ] Font size matches specification
- [ ] Font styling (bold, italic, etc.)
- [ ] Pixel-perfect alignment of all elements
- [ ] Color accuracy (if applicable)
- [ ] Page margins and spacing

## Notes:
[Any observations]

## Status: PASS / FAIL
```

---

## Implementation Timeline

- **Week 1:**
  - Set up Mailosaur account
  - Implement email automation
  - Test email extraction

- **Week 2:**
  - Integrate PDFBox
  - Implement basic PDF validation
  - Test content extraction

- **Week 3:**
  - Implement alignment checks
  - Create reporting framework
  - Integrate with existing tests

- **Week 4:**
  - Pilot on 5-10 testcases
  - Refine and optimize
  - Document manual verification process

---

## Troubleshooting

### Email Not Received
- Check Mailosaur dashboard for messages
- Verify server ID and API key
- Increase timeout if needed
- Check spam folder (unlikely with Mailosaur)

### PDF Parsing Errors
- Verify PDF is not corrupted
- Check PDFBox version compatibility
- Validate PDF format (should be standard PDF)

### Alignment Validation Issues
- Adjust tolerance values
- Verify coordinate system understanding
- Check page dimensions

---

## Next Steps After Implementation

1. **Monitor and Measure:**
   - Track actual time savings
   - Measure false positive/negative rates
   - Collect team feedback

2. **Optimize:**
   - Refine alignment validation logic
   - Improve error messages
   - Enhance reporting

3. **Scale:**
   - Expand to remaining testcases
   - Consider additional validations
   - Integrate with CI/CD pipeline

