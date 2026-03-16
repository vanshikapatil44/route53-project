# Route-53 Project

## Introduction :
In AWS, “routes” define how network traffic is directed between resources. At a high level, routing ensures that requests (like a user visiting your website) reach the correct server or service, and AWS provides tools like Route 53 (DNS routing) and VPC route tables (network routing) to manage this.

## Architecture Diagram
![](./images/diagramar.png)

## Step 1 : Create hosted name

- A hosted zone name in AWS Route 53 is basically the domain name you want to manage.

- When you create a hosted zone in Route 53, you enter your domain name (techshruti.cloud).
- Route 53 then gives you a set of name servers (NS records).
- You update your domain registrar to point to those name servers.
- After that, Route 53 becomes the DNS service for your domain, and you can add records (A, CNAME, MX, etc.) inside that hosted zone to control how traffic is routed.

![](./images/create%20hosted%20name1.png)


## Step 2 : Create instance

- EC2 instance: This is your virtual server in AWS where your website or application runs. 
- Route 53 hosted zone: This is your domain’s DNS manager. It’s like the “address book” that tells the internet where your house is.
- Connection: You don’t create an instance inside Route 53. Instead, you create an A record (or CNAME) in Route 53 that points your domain name to the public IP or Elastic IP of your EC2 instance.

![](./images/route%20instance2.png)


## Step 3 : Create records

- Hosted Zone → Your domain container (e.g., techshruti.cloud).
- Record → A rule inside the hosted zone that tells the internet where to send traffic.
👉 Common records you create:
- A Record → Points domain to an IP (like your EC2 instance).
- CNAME Record → Points one name to another 
- Records are instructions inside Route 53 that connect your domain name to your server or service.

![](./images/create%20record%203.png)

## Step 4 : To make your EC2 instance run by domain name using Route 53 records and endpoints

- EC2 Instance
Launch your EC2 server and assign it a public IP 
- Hosted Zone in Route 53
Create a hosted zone for your domain
- Create Records
- A Record → Points your domain to the EC2 IP.
- CNAME Record → Points www.techshruti.cloud to myblog.com 
- At your domain registrar (where you bought the domain), replace the nameservers with the ones Route 53 provides.

 - when someone types techvanshika.cloud Route 53 resolves it to your EC2 endpoint (the server’s IP). The browser connects directly to your EC2 instance and loads your site.

![](./images/copy%20bucket%20endpoint%204.png)


## Step 5 : Final Output
Run the IP on internet and show the website.

![](./images/final%20output%205.png)

## Summary :

- Domain name (techvanshika.cloud) resolves to EC2 endpoint.
- Users can access the WordPress site directly via domain.
- Route 53 manages DNS, ensuring scalability and reliability.