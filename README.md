<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# VPC Endpoints

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-endpoints)

**👤 Author:** Bao Luong  
**📧 Email:** baodevops21@gmail.com  
**💼 LinkedIn:** [bluong21](https://www.linkedin.com/in/bluong21/)

---

## VPC Endpoints

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_09bcaa8a)

---

## Introducing Today's Project!

### What is Amazon VPC?

VPC (Virtual Private Cloud) is a service that lets you provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. Think of it as your own private, isolated network within AWS.

It's incredibly useful because it gives you complete control over your virtual networking environment, including your own IP address range, subnets, route tables, and network gateways.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to set up direct, private access to S3 from your VPC using VPC Endpoints.

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was that Endpoints policy is great tool to quickly block off access if you suspect attackers are using your endpoint to access your resources! Instantly switch the effect to Deny, and your Gateway is closed.

### This project took me...

This project took me 2 hours to complete.

---

## In the first part of my project...

### Step 1 - Architecture set up

In this step, I will create a VPC from scratch! Launch an EC2 instance, which you'll connect to using EC2 Instance Connect later. Then set up an S3 bucket.

### Step 2 - Connect to EC2 instance

In this step, I will connect to the EC2 instance and try access S3 through the public internet!

### Step 3 - Set up access keys

In this step, I will set up access keys because EC2 instance needs credentials to access AWS services.

### Step 4 - Interact with S3 bucket

In this step, I will create a bucket in Amazon S3. After creating this bucket, we'll learn how to access it from our EC2 instance and do things like checking what objects are in the bucket

---

## Architecture set up

I started my project by launching a VPC and launching an EC2 instance. 

Launching an EC2 instance then we will connect to it using EC2 instance connect.

I uploaded two png files into the S3 bucket we created.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_4334d777)

---

## Access keys

### Credentials

To set up my EC2 instance to interact with my AWS environment, I configured the access keys, secret keys, default region, and output format.

Access keys are credentials for your applications and other servers to log into AWS and talk to your AWS services/resources.

Secret access keys are the password that pairs with your access key ID (your username). You need both to access AWS services.

### Best practice

Although I'm using access keys in this project, a best practice alternative is to use AWS CloudShell is a browser-based, pre-authenticated shell that you can use directly from the AWS Management Console. It provides a Linux environment with common AWS CLI tools, SDKs, and utilities pre-installed, allowing you to quickly manage your AWS resources without needing to set up a local environment.

---

## Connecting to my S3 bucket

The command I ran was aws s3 ls, which is a command used to list the S3 buckets in your account.

The terminal responded with the with the name of the EC2 that we created. This indicated the EC2 has access to S3.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_4334d778)

---

## Connecting to my S3 bucket

Another CLI command I ran was aws s3 ls s3://nextwork-vpc-project-bao which returned the two images we uploaded into S3.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_4334d779)

---

## Uploading objects to S3

To upload a new file to my bucket, I first ran the command sudo touch /tmp/test.txt.

This command creates a blank .txt file in your EC2 instance.

The second command I ran was aws s3 cp /tmp/test.txt s3://nextwork-vpc-project-bao.

This command will upload that file into your bucket.

The third command I ran was aws s3 ls s3://nextwork-vpc-project-bao which validated that what objects are listed in the bucket now.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_3e1e79a2)

---

## In the second part of my project...

### Step 5 - Set up a Gateway

In this step, I will up a way for the VPC and S3 to communicate direclty.

### Step 6 - Bucket policies

We're going to block off the S3 bucket from ALL traffic except traffic coming from the endpoint.

It's the ultimate test - if the endpoint was truly set up properly, then your EC2 instance should still be able to access S3. Otherwise, the instance's access is blocked!

### Step 7 - Update route tables

In this step, I will test your VPC endpoint set up and troubleshoot a connectivity issue

### Step 8 - Validate endpoint conection

In this step, I will test the VPC endpoint set up (again) and restrict the VPC's acccess to your AWS environment.

---

## Setting up a Gateway

I set up an S3 Gateway, which is a type of endpoint used specifically for Amazon S3 and DynamoDB (DynamoDB is an AWS database service).

Gateways work by simply adding a route to your VPC route table that directs traffic bound for S3 or DynamoDB to head straight for the Gateway instead of the internet.

### What are endpoints?

An endpoint is a service that allows private connections between your VPC and other AWS services without needing the traffic to go over the internet.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_09bcaa8a)

---

## Bucket policies

A bucket policy is a type of IAM policy designed for setting access permissions to an S3 bucket.

My bucket policy will get to decide who can access the bucket and what actions they can perform with it.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_7316a13d)

---

## Bucket policies

Right after saving my bucket policy, my S3 bucket page showed 'denied access' warnings. This was because the policy denies all actions unless they come from your VPC endpoint. This means any attempt to access your bucket from other sources, including the AWS Management Console, is blocked!

I also had to update my route table because If your route table doesn't have a route that directs traffic bound for S3 to your VPC endpoint, traffic from your EC2 instance is actually trying to get to your S3 bucket through the public internet instead.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_4ec7821f)

---

## Route table updates

To update my route table:

1. I selected Endpoints from the left-hand navigation panel in your VPC console.

2. Selected the checkbox next to your endpoint and then select the Route tables tab.

3. Chose Manage route tables and select the checkbox next to your public route table.

4. Finally, I selected Modify route tables to apply the changes.

This will ensure that traffic bound for Amazon S3 from your EC2 instance is directed through your VPC endpoint, rather than attempting to go over the public internet

After updating the public subnet's route table, the terminal successfully list the contents of the S3 bucket when I run the aws s3 ls s3://nextwork-vpc-project-[[YOURNAME="enter your name here"]] command. This indicates a successful VPC endpoint connection!

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_d116818e)

---

## Endpoint policies

An endpoint policy is is a resource policy that you can attach to a VPC endpoint to control access to the service that the endpoint connects to. By default, a VPC endpoint allows full access to the associated AWS service.

You can modify this policy to be more granular with access. For example, you can change the policy's effect from "Effect": "Allow" to "Effect": "Deny" to quickly block all access through the endpoint.

I updated my endpoint's policy by changing the "Effect": "Allow" line to "Effect": "Deny".

I could see the effect of this right away, because the EC2 instance could no longer access the S3 bucket through the VPC endpoint.

![Image](http://learn.nextwork.org/stimulated_brown_festive_kaffir_lime/uploads/aws-networks-endpoints_3e1e79a3)

---

---
