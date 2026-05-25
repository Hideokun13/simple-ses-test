# Simple AWS SES Email Sending API

A simple and lightweight Node.js Express API to send emails using AWS Simple Email Service (SES).

## Features

- **Express.js API**: A simple POST route to trigger emails.
- **AWS SDK v3**: Uses the modern `@aws-sdk/client-ses` package.
- **Environment Configuration**: Secure configuration via `.env` or `.env.local` files using `dotenv`.

---

## Prerequisites

1. **AWS Account**: An active AWS account.
2. **AWS SES Setup**:
   - Verified sender email address in AWS SES console (e.g. `cedt-service-noreply@cp.eng.chula.ac.th`).
   - If your AWS account is in the **SES Sandbox**, you can *only* send emails to other verified email addresses.
3. **AWS Credentials**: An IAM user with SES sending permissions (`ses:SendEmail` or `ses:SendRawEmail`) along with an Access Key ID and Secret Access Key.

---

## Installation

1. Clone or copy the repository files.
2. Install the dependencies:
   ```bash
   npm install
   ```

---

## Configuration

Create a `.env.local` or `.env` file in the root directory and specify your credentials:

```env
AWS_REGION=ap-southeast-1
AWS_ACCESS_KEY_ID=your_aws_access_key_id
AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
SENDER_EMAIL=your_verified_sender_email@example.com
PORT=3000
```

---

## Running the Server

Start the API server:
```bash
node index.js
```

The server will run on `http://localhost:3000` (or the port specified in your `.env` file).

---

## API Documentation

### Send Email

Sends a text email using AWS SES.

- **URL**: `/send-email`
- **Method**: `POST`
- **Headers**:
  - `Content-Type: application/json`

#### Request Body
```json
{
  "to": "recipient@example.com",
  "subject": "Hello from AWS SES",
  "body": "This is the body of the test email."
}
```

#### Success Response
- **Code**: `200 OK`
- **Content**:
  ```json
  {
    "message": "Email sent successfully",
    "messageId": "0100018f6f00e9a5-a3bc8c19-75c1-401d-92db-ea24dfc0d603-000000"
  }
  ```

#### Error Response
- **Code**: `400 Bad Request` (Missing required fields)
  ```json
  {
    "error": "Missing required fields: to, subject, body"
  }
  ```
- **Code**: `500 Internal Server Error` (AWS SES rejection or credential issues)
  ```json
  {
    "error": "Failed to send email",
    "details": "Error message description"
  }
  ```
