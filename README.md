# MADUFORO CHIAMAKA FAVOUR 
# ALT/SOE/024/4885 


***This repository contains the overview of Maduforo Chiamaka's AWS setup project***

## Task 1: Static Website Hosting (S3 + IAM)
- **Buckets Created**
  - `cloudlaunch-site-bucket-faveeee` → public, static website hosting enabled.
  - `cloudlaunch-private-bucket-faveeee` → private bucket, no public access.
  - `cloudlaunch-visible-only-bucket-faveeee` → private bucket, no object access.

- **Website Hosting**
  - Uploaded `index.html` to `cloudlaunch-site-bucket`.
  - Enabled **Static Website Hosting**.
  - Configured bucket policy to allow public read:  
  - Json policy below:
    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Allow",
          "Principal": "*",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::cloudlaunch-site-bucket-faveeee/*"
        }
      ]
    }
    

- **Website URL**  
  - S3 Endpoint: `http://cloudlaunch-site-bucket-faveeee.s3-website-eu-west-1.amazonaws.com/`  
  - My CloudFront Distribution: `d2crw4ecuoqcwa.cloudfront.net`

- **IAM User**
  - Created `cloudlaunch-user` with restricted permissions.
  - Custom IAM Policy (JSON in `/policies/s3-policy.json`):  
    - `s3:ListBucket` on all three buckets.
    - `s3:GetObject` on site bucket.
    - `s3:GetObject` + `s3:PutObject` on private bucket.
    - **No access** to visible-only bucket objects.



## Task 2: VPC Design

- **VPC**
  - Name: `cloudlaunch-vpc`
  - CIDR: `10.0.0.0/16`

- **Subnets**
  - Public Subnet → `10.0.1.0/24`
  - App Subnet → `10.0.2.0/24`
  - DB Subnet → `10.0.3.0/28`

- **Internet Gateway**
  - Created `cloudlaunch-igw` and attached to VPC.

- **Route Tables**
  - `cloudlaunch-public-rt` → associated with Public Subnet → has route `0.0.0.0/0 → IGW`.
  - `cloudlaunch-app-rt` → associated with App Subnet → private only.
  - `cloudlaunch-db-rt` → associated with DB Subnet → private only.

- **Security Groups**
  - `cloudlaunch-app-sg`: allows HTTP (80) from within `10.0.0.0/16`.
  - `cloudlaunch-db-sg`: allows MySQL (3306) only from App Subnet.

- **IAM Policy for VPC Read-Only** (JSON in `/policies/vpc-readonly-policy.json`):
  ```json
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": [
          "ec2:DescribeVpcs",
          "ec2:DescribeSubnets",
          "ec2:DescribeRouteTables",
          "ec2:DescribeSecurityGroups"
        ],
        "Resource": "*"
      }
    ]
  }

**In Conclusion, this exercise covered,**

- Hosting a static site on S3 with IAM-based access control.
- Designing a secure VPC with public and private subnets.
- Creating and applying IAM policies for restricted access.
