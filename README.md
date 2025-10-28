# Task-6-Host-and-Deploy-a-Web-Application-on-the-Cloud
To deploy a static or dynamic web application (like a simple portfolio or basic HTML app) on a cloud platform using a virtual machine, App Engine, or web hosting service.  This helps interns understand application deployment, public access, instance configuration, and domain management.

## 🧠 Outcome
By completing this task, I learned how to:
- Create and configure an **S3 bucket**.
- Upload and manage web files in AWS.
- Enable **Static Website Hosting**.
- Apply **Bucket Policies** for public read access.
- Access the website through a **public URL**.

---

## 🛠 Tools Used
- **AWS S3** (Static Website Hosting)
- **Web Browser**
- **VS Code** (for editing HTML/CSS)
- **GitHub** (optional, for source code)

---

## 📄 Steps Followed

### 1️⃣ Create Web Files
Created a simple HTML file named `index.html`:

<!DOCTYPE html>

<html lang="en">
  
<head>
  
  <meta charset="UTF-8" />
  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
  <title>My Cloud App</title>
  
  <style>
    
    body {
      
      text-align: center;
      
      font-family: Arial, sans-serif;
      
      margin-top: 10%;
      
      background-color: #eef5ff;
      
    }
    
    h1 {
      
      color: #3366cc;
      
    }
    
    p {
      
      color: #444;
      
      font-size: 18px;
      
    }
    
  </style>
  
</head>

<body>
  
  <h1>☁ Hello from the Cloud!</h1>
  
  <p>This is my first web app hosted on AWS S3.</p>
  
</body>

</html>


### 2️⃣ Create S3 Bucket

Opened AWS Console → S3

Clicked Create Bucket

Gave a unique bucket name: my-cloud-app-nakshatra

Selected region: Asia Pacific (Mumbai)

Un-checked “Block all public access”

Created the bucket ✅

### 3️⃣ Upload Website Files

Uploaded index.html to the S3 bucket using Upload → Add files.

### 4️⃣ Enable Static Website Hosting

Opened Properties tab

Scrolled to Static website hosting → Edit

Enabled hosting and set index document to index.html

Saved changes

### 5️⃣ Add Bucket Policy

Added a public-read policy:

{

  "Version": "2012-10-17",
  
  "Statement": [
  
  {
  
   "Sid": "PublicReadGetObject",
   
   "Effect": "Allow",
 
   "Principal": "*",
   
   "Action": "s3:GetObject",
   
   "Resource": "arn:aws:s3:::my-cloud-app-nakshatra/*"
   
  }
  
]
  
}

### 6️⃣ Make Objects Public

Selected index.html

Clicked Actions → Make public using ACL

Confirmed ✅

### 7️⃣ Verify Deployment

Visited the S3 website endpoint → saw the live “Hello Cloud!” page 🌐

### Screenshots

1. s3 bucket
2. bucket list
3. Live website URL
4. Cloud app
5. index file

### 🧹 Cleanup

To avoid charges:

1.Empty the bucket

2.Delete the bucket

3.Verify deletion in AWS S3 console

## 👩‍💻 Author

S. Nakshatra
Intern at Elevate Labs | Cloud Deployment Task 6
