# 📄 Automated AWS Receipt Processing System

## 📋 Table of Contents

- [🎯 Project Overview](#project-overview)
- [🏗️ Architecture and Services](#architecture-and-services)
- [⏱️ Project Timeline and Cost](#project-timeline-and-cost)
- [🚀 Implementation Steps](#implementation-steps)
- [💾 Storage and Database Setup](#storage-and-database-setup)
- [📧 Notification Setup](#notification-setup)
- [⚡ Lambda Function Processing](#lambda-function-processing)
- [🔗 Integration and Testing](#integration-and-testing)
- [🗑️ Project Cleanup](#project-cleanup)
- [💡 Improvement Ideas](#improvement-ideas)

## 🎯 Project Overview

This project focuses on automating receipt processing using AWS services. Instead of manually handling receipts—which can be time-consuming, error-prone, and difficult to scale—this system extracts structured data from receipts and stores it efficiently for record-keeping and auditing.

The system operates by accepting receipt images or PDFs, automatically extracting key information using AI-powered OCR, storing the data in a structured database, and sending email notifications with the processed results.

## 🏗️ Architecture and Services

### 🎨 System Architecture

The architecture consists of five main layers:

- **💾 Storage Layer**: Amazon S3 stores receipt images and PDFs
- **🤖 Processing Layer**: Amazon Textract extracts text from receipts using AI-powered OCR
- **🗄️ Database Layer**: DynamoDB stores the extracted data in a structured format
- **📨 Notification System**: Amazon SES sends email alerts with receipt details
- **⚡ Compute Layer**: AWS Lambda automates the workflow by processing receipts in real-time

### ✍️ Architectural Diagram

![Diagram](Images/diagram.png)

### 🛠️ AWS Services Used

1. **📦 Amazon S3** - Stores uploaded receipt images and PDFs **[Storage]**
2. **🔍 Amazon Textract** - Extracts text and structured data from scanned receipts **[AI/ML]**
3. **💾 Amazon DynamoDB** - Stores extracted receipt data in a structured format **[Database]**
4. **📧 Amazon SES** - Sends email notifications with extracted receipt details **[Messaging]**
5. **⚡ AWS Lambda** - Automates the processing workflow for real-time execution **[Compute]**
6. **🛡️ IAM Roles & Policies** - Ensures secure access between services **[Security]**

## ⏱️ Project Timeline and Cost

- **⏰ Estimated Time**: 2 hours
- **💰 Cost**: Free (AWS Free Tier Eligible)

## 🚀 Implementation Steps

The project implementation follows these sequential steps:

1. **💾 Storage and Database Setup**: S3 bucket and DynamoDB Table
2. **📧 Notification Setup**: Configuring Amazon SES
3. **⚡ Processing Setup**: Creating a Lambda function
4. **🔗 Integration and Testing**: Connecting all components and validating the workflow

## 💾 Storage and Database Setup

### 📦 Step 1: Set Up S3 Buckets for Receipt Storage

Amazon S3 provides the ideal solution for storing receipt files with durability, availability, and security features.

#### ⚙️ Configuration Steps

1. **🌐 Navigate to Amazon S3**

   - Sign in to the AWS Management Console
   - Navigate to the Amazon S3 service

![1](Images/1.png)

2. **🆕 Create Bucket**

- Click "Create bucket"
- Select "Bucket type" as General purpose

![2](Images/2.png)

- Enter a unique bucket name (e.g., "automated-receipts-yourusername")
- **⚠️ Important**: Keep all default settings for bucket configuration
- Click "Create bucket"

![3](Images/3.png)

3. **📁 Create Organizational Structure** (Recommended)

- Navigate into your newly created bucket

![4](Images/4.png)

- Click "Create folder" and name it "incoming" for new receipt uploads

![5](Images/5.png)

The S3 bucket serves as both the starting point and archive for the receipt processing workflow. Users upload receipt images/PDFs to the "incoming" folder, which automatically triggers the Lambda function while maintaining original documents for audit purposes.

### 🗄️ Step 2: Create DynamoDB Table for Structured Data Storage

DynamoDB provides consistent single-digit millisecond response times at any scale, making it ideal for storing extracted receipt data.

#### ⚙️ Configuration Steps

1. **🌐 Navigate to DynamoDB**

- Access DynamoDB in the AWS Console

![6](Images/6.png)

- Click "Create table"

![7](Images/7.png)

2. **⚙️ Configure Table Basics**

- **📝 Table name**: "Receipts"
- **🔑 Partition key**: "receipt_id" (String type)
- **🔢 Sort key**: "date" (String type)
- Leave default settings for all other options
- Click "Create table"

![8](Images/8.png)

- Review and create
  - Leave default settings for the rest of the options
  - Click "Create table"
- AWS will provision your table (this typically takes less than a minute)

![9](Images/9.png)
![10](Images/10.png)
![11](Images/11.png)

3. **📊 DynamoDB Table Setup**

- After creating your "Receipts" table in DynamoDB:

  - The table will initially show "No items" as seen in the screenshot
  - Items will only appear after:

    1. Receipt files are uploaded to the S3 "incoming" folder
    2. The Lambda function processes these uploads
    3. Extracted data is stored in this DynamoDB table

- This empty state is normal and indicates the table is ready to receive data once the workflow begins.

![12](Images/12.png)

#### 📊 Data Model Structure

The DynamoDB table stores the following attributes for each receipt:

| 📝 Attribute        | 🏷️ Type | 📄 Description                              |
| ------------------- | ------- | ------------------------------------------- |
| receipt_id          | String  | 🆔 Unique identifier for the receipt        |
| date                | String  | 📅 Receipt date in YYYY-MM-DD format        |
| vendor_name         | String  | 🏪 Name of the vendor/store                 |
| total_amount        | Number  | 💰 Total amount of the purchase             |
| tax_amount          | Number  | 🧾 Tax amount (if available)                |
| items               | List    | 📋 Array of line items from the receipt     |
| receipt_url         | String  | 🔗 Link to the original receipt image in S3 |
| processed_timestamp | String  | ⏰ When the receipt was processed           |
| currency            | String  | 💱 Currency code (USD, EUR, etc.)           |

The DynamoDB table serves as the structured data repository for all processed receipts:

1. The Lambda function extracts data from receipts using Amazon Textract
2. The extracted data is formatted according to the data model
3. The Lambda function writes this data to the DynamoDB table
4. Applications and reports can query the table for receipt information
5. The original receipt images remain in S3, linked via the receipt_url attribute

## 📧 Notification Setup

### 🔧 Step 1: Configure Amazon SES for Email Notifications

Amazon SES provides reliable, cost-effective email notifications for receipt processing updates.

#### 🆕 Identity Creation Process

1. **🌐 Navigate to Amazon SES**

![13](Images/13.png)

- Go to Configuration > Identities

![14](Images/14.png)

- Click "Create identity"

![15](Images/15.png)

2. **⚙️ Configure Email Identity**

![16](Images/16.png)

- Select "Email address" option
  - Note: For production systems, you might want to verify an entire domain instead
- Enter your sender email address e.g. receipts-noreply@yourcompany.com
- Click "Create identity"

![17](Images/17.png)

### ✅ Step 2: Email Verification

1. **✉️ Complete Verification Process**
   - Check your email inbox for AWS verification message
   - Click the verification link in the email
   - Confirm verification on the AWS console

![18](Images/18.png)
![19](Images/19.png)

### ⚙️ Step 3: Configure Notification Options

#### 📧 Email Configuration Options

- **🔄 Option 1**: Use the same email for sender and recipient (recommended for testing)
- **🔀 Option 2**: Use different sender and recipient emails (requires verification of both addresses)

**⚠️ Important**: While in SES sandbox mode, both sender and recipient emails must be verified.

![20](Images/20.png)

## ⚡ Lambda Function Processing

### 🔐 Step 1: Create IAM Role

Lambda functions require specific permissions to access other AWS services.

#### 📜 Required Policies

1. **🌐 Navigate to IAM**

![21](Images/21.png)

- Go to Roles > Create role

![22](Images/22.png)

- Select "AWS service" > "Lambda"

![23](Images/23.png)
![24](Images/24.png)

2. **🔗 Attach Permissions Policies**

![25](Images/25.png)

- `AmazonS3ReadOnlyAccess` - 📖 Reading from S3 buckets
- `AmazonTextractFullAccess` - 🔍 Document analysis with Textract
- `AmazonDynamoDBFullAccess` - ✍️ Writing extracted data to DynamoDB
- `AmazonSESFullAccess` - 📧 Sending email notifications
- `AWSLambdaBasicExecutionRole` - 📝 Writing logs to CloudWatch

3. **🏷️ Name and Create Role**

- Role name: "ReceiptProcessingLambdaRole"

![26](Images/26.png)
![27](Images/27.png)

- Click "Create role"

![28](Images/28-a.png)

- Validate role creation

![28](Images/28.png)

### ⚡ Step 2: Create Lambda Function

![29](Images/29.png)
![30](Images/30.png)

#### ⚙️ Basic Configuration

1. **🔧 Function Setup**

   - Function name: "ReceiptProcessor"
   - Runtime: Python 3.9
   - Architecture: x86_64

![31](Images/31.png)

- Execution role: Use existing role "ReceiptProcessingLambdaRole"

![32](Images/32.png)

![33](Images/33.png)

2. **⏰ Adjust Function Settings**

- Navigate to the **Configuration** tab
- Select **General configuration**
- Click **Edit**

![34](Images/34.png)

- **⏱️ Timeout**: Change from 3 seconds to 3 minutes (180 seconds)
- This extended timeout accommodates Textract processing time
- Click **Save**

![35](Images/35.png)

3. **🌍 Configure Environment Variables**

- Configure Environment Variables
  - Still in the "Configuration" tab, select **Environment variables**
  - Click **Edit**

![36](Images/36.png)

- Add the following key-value pairs:

| 🔑 Key              | 🎯 Value                        | 📋 Purpose                |
| ------------------- | ------------------------------- | ------------------------- |
| DYNAMODB_TABLE      | Receipts                        | 🗄️ DynamoDB table name    |
| SES_SENDER_EMAIL    | your-verified-email@example.com | 📤 SES sender email       |
| SES_RECIPIENT_EMAIL | recipient-email@example.com     | 📧 Notification recipient |

![37](Images/37.png)

- Click **Save**

### Lambda Environment Variables:

![38](Images/38.png)

The Lambda function forms the core of the receipt processing workflow:

1. When a new receipt is uploaded to S3, it triggers the Lambda function
2. Lambda retrieves the receipt file from S3
3. Lambda calls Amazon Textract to extract data from the receipt
4. Lambda processes and structures the extracted data
5. Lambda writes the structured data to DynamoDB
6. Lambda sends a notification email via SES
7. Lambda moves the original receipt to the "processed" folder

### 💻 Step 3: Lambda Function Code

![39](Images/39.png)
![40](Images/40.png)

- Copy and paste the following code:

The Lambda function code integrates all AWS services to create a seamless receipt processing workflow.

```python
import json
import os
import boto3
import uuid
from datetime import datetime
import urllib.parse

# Initialize AWS clients
s3 = boto3.client('s3')
textract = boto3.client('textract')
dynamodb = boto3.resource('dynamodb')
ses = boto3.client('ses')

# Environment variables
DYNAMODB_TABLE = os.environ.get('DYNAMODB_TABLE', 'Receipts')
SES_SENDER_EMAIL = os.environ.get('SES_SENDER_EMAIL', 'your-email@example.com')
SES_RECIPIENT_EMAIL = os.environ.get('SES_RECIPIENT_EMAIL', 'recipient@example.com')

def lambda_handler(event, context):
    try:
        # Get the S3 bucket and key from the event
        bucket = event['Records'][0]['s3']['bucket']['name']
        # URL decode the key to handle spaces and special characters
        key = urllib.parse.unquote_plus(event['Records'][0]['s3']['object']['key'])

        print(f"Processing receipt from {bucket}/{key}")

        # Verify the object exists before proceeding
        try:
            s3.head_object(Bucket=bucket, Key=key)
            print(f"Object verification successful: {bucket}/{key}")
        except Exception as e:
            print(f"Object verification failed: {str(e)}")
            raise Exception(f"Unable to access object {key} in bucket {bucket}: {str(e)}")

        # Step 1: Process receipt with Textract
        receipt_data = process_receipt_with_textract(bucket, key)

        # Step 2: Store results in DynamoDB
        store_receipt_in_dynamodb(receipt_data, bucket, key)

        # Step 3: Send email notification
        send_email_notification(receipt_data)

        return {
            'statusCode': 200,
            'body': json.dumps('Receipt processed successfully!')
        }
    except Exception as e:
        print(f"Error processing receipt: {str(e)}")
        return {
            'statusCode': 500,
            'body': json.dumps(f'Error: {str(e)}')
        }

def process_receipt_with_textract(bucket, key):
    """Process receipt using Textract's AnalyzeExpense operation"""
    try:
        print(f"Calling Textract analyze_expense for {bucket}/{key}")
        response = textract.analyze_expense(
            Document={
                'S3Object': {
                    'Bucket': bucket,
                    'Name': key
                }
            }
        )
        print("Textract analyze_expense call successful")
    except Exception as e:
        print(f"Textract analyze_expense call failed: {str(e)}")
        raise

    # Generate a unique ID for this receipt
    receipt_id = str(uuid.uuid4())

    # Initialize receipt data dictionary
    receipt_data = {
        'receipt_id': receipt_id,
        'date': datetime.now().strftime('%Y-%m-%d'),  # Default date
        'vendor': 'Unknown',
        'total': '0.00',
        'items': [],
        's3_path': f"s3://{bucket}/{key}"
    }

    # Extract data from Textract response
    if 'ExpenseDocuments' in response and response['ExpenseDocuments']:
        expense_doc = response['ExpenseDocuments'][0]

        # Process summary fields (TOTAL, DATE, VENDOR)
        if 'SummaryFields' in expense_doc:
            for field in expense_doc['SummaryFields']:
                field_type = field.get('Type', {}).get('Text', '')
                value = field.get('ValueDetection', {}).get('Text', '')

                if field_type == 'TOTAL':
                    receipt_data['total'] = value
                elif field_type == 'INVOICE_RECEIPT_DATE':
                    # Try to parse and format the date
                    try:
                        receipt_data['date'] = value
                    except:
                        # Keep the default date if parsing fails
                        pass
                elif field_type == 'VENDOR_NAME':
                    receipt_data['vendor'] = value

        # Process line items
        if 'LineItemGroups' in expense_doc:
            for group in expense_doc['LineItemGroups']:
                if 'LineItems' in group:
                    for line_item in group['LineItems']:
                        item = {}
                        for field in line_item.get('LineItemExpenseFields', []):
                            field_type = field.get('Type', {}).get('Text', '')
                            value = field.get('ValueDetection', {}).get('Text', '')

                            if field_type == 'ITEM':
                                item['name'] = value
                            elif field_type == 'PRICE':
                                item['price'] = value
                            elif field_type == 'QUANTITY':
                                item['quantity'] = value

                        # Add to items list if we have a name
                        if 'name' in item:
                            receipt_data['items'].append(item)

    print(f"Extracted receipt data: {json.dumps(receipt_data)}")
    return receipt_data

def store_receipt_in_dynamodb(receipt_data, bucket, key):
    """Store the extracted receipt data in DynamoDB"""
    try:
        table = dynamodb.Table(DYNAMODB_TABLE)

        # Convert items to a format DynamoDB can store
        items_for_db = []
        for item in receipt_data['items']:
            items_for_db.append({
                'name': item.get('name', 'Unknown Item'),
                'price': item.get('price', '0.00'),
                'quantity': item.get('quantity', '1')
            })

        # Create item to insert
        db_item = {
            'receipt_id': receipt_data['receipt_id'],
            'date': receipt_data['date'],
            'vendor': receipt_data['vendor'],
            'total': receipt_data['total'],
            'items': items_for_db,
            's3_path': receipt_data['s3_path'],
            'processed_timestamp': datetime.now().isoformat()
        }

        # Insert into DynamoDB
        table.put_item(Item=db_item)
        print(f"Receipt data stored in DynamoDB: {receipt_data['receipt_id']}")
    except Exception as e:
        print(f"Error storing data in DynamoDB: {str(e)}")
        raise

def send_email_notification(receipt_data):
    """Send an email notification with receipt details"""
    try:
        # Format items for email
        items_html = ""
        for item in receipt_data['items']:
            name = item.get('name', 'Unknown Item')
            price = item.get('price', 'N/A')
            quantity = item.get('quantity', '1')
            items_html += f"<li>{name} - ${price} x {quantity}</li>"

        if not items_html:
            items_html = "<li>No items detected</li>"

        # Create email body
        html_body = f"""
        <html>
        <body>
            <h2>Receipt Processing Notification</h2>
            <p><strong>Receipt ID:</strong> {receipt_data['receipt_id']}</p>
            <p><strong>Vendor:</strong> {receipt_data['vendor']}</p>
            <p><strong>Date:</strong> {receipt_data['date']}</p>
            <p><strong>Total Amount:</strong> ${receipt_data['total']}</p>
            <p><strong>S3 Location:</strong> {receipt_data['s3_path']}</p>

            <h3>Items:</h3>
            <ul>
                {items_html}
            </ul>

            <p>The receipt has been processed and stored in DynamoDB.</p>
        </body>
        </html>
        """

        # Send email using SES
        ses.send_email(
            Source=SES_SENDER_EMAIL,
            Destination={
                'ToAddresses': [SES_RECIPIENT_EMAIL]
            },
            Message={
                'Subject': {
                    'Data': f"Receipt Processed: {receipt_data['vendor']} - ${receipt_data['total']}"
                },
                'Body': {
                    'Html': {
                        'Data': html_body
                    }
                }
            }
        )

        print(f"Email notification sent to {SES_RECIPIENT_EMAIL}")
    except Exception as e:
        print(f"Error sending email notification: {str(e)}")
        # Continue execution even if email fails
        print("Continuing execution despite email error")
```

#### 🏗️ Code Architecture Overview

The Lambda function consists of four main components:

1. **🎯 Lambda Handler**: Entry point that coordinates the entire workflow
2. **🔍 Textract Processing**: Extracts structured data from receipt images
3. **💾 DynamoDB Storage**: Saves the processed data to the database
4. **📧 Email Notification**: Sends formatted results via email

Key features of the implementation:

- **🛡️ Robust Error Handling**: Try-catch blocks with detailed logging
- **🎛️ Default Values**: Graceful handling of missing or malformed data
- **🆔 Unique Identifiers**: UUID generation for receipt tracking
- **🔄 Flexible Data Extraction**: Handles various receipt formats
- **✨ HTML Email Formatting**: Professional notification appearance

## 🔗 Integration and Testing

### 🔔 Step 1: Setup S3 Event Notification Trigger

The S3 event trigger creates the automated connection between file uploads and processing.

#### ⚙️ Configuration Steps

1. **🏠 Access S3 Bucket Properties**

   - Navigate to your S3 bucket

![41](Images/41.png)

- Go to Properties tab

![42](Images/42.png)

- Scroll to "Event Notifications" section

![44](Images/44.png)

2. **🆕 Create Event Notification**
   - Click "Create event notification"

![45](Images/45.png)

- **🏷️ Name**: "ReceiptUploadEvent"
- **📂 Prefix**: "incoming/" (if using folders)
- **⚡ Event types**: Select "All object create events"

![46](Images/46.png)

- **🎯 Destination**: Lambda Function

![47](Images/47.png)

- **⚡ Lambda function**: Select "ReceiptProcessor"
- Click "Save"

The S3 event notification creates the automated workflow for receipt processing:

1. When a receipt image is uploaded to S3, it generates an event
2. The event notification system detects this upload event
3. If the file matches the configured prefix and suffix filters, S3 invokes the Lambda function
4. The Lambda function receives event data including the bucket name and file key
5. Processing begins automatically without any manual intervention

### 🧪 Step 2: End-to-End Testing

#### 🔬 Test Process

1. **⬆️ Upload Test Receipt**

   - Navigate to your S3 bucket

![48](Images/48.png)

- Upload a receipt image to the "incoming" folder

![49](Images/49.png)

![51](Images/51.png)

- Wait 10-15 seconds for processing

2. **📊 Monitor Lambda Execution**

   - Go to Lambda > Functions > ReceiptProcessor
   - Select "Monitor" tab

![52](Images/52.png)

- Check for recent function invocations

  - 📝Note: It may take a few minutes for the Lambda execution to appear in the monitoring dashboard. If you don't see your execution immediately, wait 2-3 minutes and refresh the page.
  - ❗Important: Uploading a receipt in Step 1 is mandatory to trigger the Lambda function execution.

![54](Images/54.png)

![55](Images/55.png)

- Click "View logs in CloudWatch" for detailed execution logs

![56](Images/56.png)

- What to Look For:
  - You may encounter this error: 'Log group '/aws/lambda/ReceiptProcessor' does not exist for account ID '211125755223''

![57](Images/57.jpg)

- This occurs because the CloudWatch log group isn't created until your Lambda function runs for the first time. To resolve:

  1. Upload a receipt to trigger your Lambda function
  2. Wait 2-3 minutes
  3. Refresh the CloudWatch Logs page
  4. Successful function invocation

![59](Images/59.png)

- Log entries showing processing steps

![60](Images/60.png)

3. **✅ Verify DynamoDB Storage**

   - Go to DynamoDB > Tables > Receipts
   - Select "Items" tab

![61](Images/61.png)

- Look for your recently processed receipt

- Check:
  - Receipt data is stored correctly
  - Key fields (vendor, date, total amount) are accurate

![63](Images/63.png)

- Line items were extracted properly

4. **📧 Check Email Notifications**

- Open your configured recipient email
- Look for email with subject "Receipt Processed: [vendor] - $[total]"
- Verify receipt details in email body

![64](Images/64.png)

#### 🔧 Troubleshooting Common Issues

- **❌ No Lambda trigger**: Verify S3 event configuration
- **⚠️ Processing errors**: Review CloudWatch logs for error details
- **❓ Missing data**: Check Textract extraction results
- **📝 CloudWatch log group error**: Upload a receipt first to create the log group

## 🗑️ Project Cleanup

When you're finished with the project, follow these steps to avoid ongoing charges:

1. **🗂️ Delete S3 Bucket**

   - Remove all uploaded receipt files
   - Delete the bucket

2. **🛑 Stop Textract Processing**

   - Ensure no further API calls are made

3. **💾 Delete DynamoDB Table**

   - Remove stored receipt data
   - Delete the table

4. **📧 Disable SES Notifications**

   - Remove verified email addresses if no longer needed

5. **🔐 Remove IAM Roles and Policies**
   - Delete the "ReceiptProcessingLambdaRole"

## 💡 Improvement Ideas

After completing the basic system, consider these enhancements:

### 🚀 Simple Enhancements

- **🌐 Web Upload Form**: Create an HTML page hosted on S3 for direct receipt uploads
- **🏷️ Expense Categories**: Add categorization fields to DynamoDB (Food, Travel, Office Supplies)
- **📊 Monthly Reporting**: Lambda function to generate expense summaries
- **🖼️ Image Optimization**: Compress receipt images before storage
- **🚨 Error Notifications**: SNS alerts for processing failures

### ⭐ Advanced Features

- **📋 Receipt Status Tracking**: Add status fields (Processed, Pending, Rejected)
- **🔒 Basic Authentication**: Implement Amazon Cognito for secure access
- **📈 Data Analytics**: Integration with Amazon QuickSight for expense reporting
- **📱 Mobile App**: React Native or Flutter app for mobile receipt capture
- **📄 Multi-format Support**: Enhanced processing for various document types

## 🎉 Conclusion

This Automated AWS Receipt Processing System demonstrates the power of serverless architecture for document processing workflows. The system automatically extracts structured data from receipt images, stores it in a searchable database, and provides immediate notifications—all without managing servers or infrastructure.

The modular design allows for easy enhancement and scaling as business requirements grow. Each AWS service performs a specific function, creating a resilient and maintainable solution for automated document processing.
