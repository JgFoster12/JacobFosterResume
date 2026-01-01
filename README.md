# JacobFosterResume
Static website stored in an AWS S3 bucket, hosted by AWS Route 53, and delivered by AWS CloudFront.

The purpose of this repository is to document and showcase my experience utilizing AWS to host a highly available and secure static website, balancing security and cost savings without compromising security.  

Implementation process:

1. Create a front-end website utilizing generative AI. Copilot generated an HTML and CSS file which I customized using visual studio code.
2. Create an Amazon S3 bucket.
   a. Upload Index.html and style.css files into the S3 bucket.
   b. Disable blockpublic access and enable static website hosting.
3. Register domain name with AWS Route 53 and configure DNS settings.
4. Configure DNS settings with CloudFront
   a. Redirect all http traffic to https.
   b. Add DNS records to hosted zone.
   c. Request and register SSL certificate.
   d. Add alternate domain names to direct traffic to public domain name.
5. Tested and confirmed functionality.

URL: https://jacobfosterportfolio.com 
