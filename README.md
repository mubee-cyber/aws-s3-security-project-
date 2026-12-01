Securing Cloud Storage Using AWS S3

 Project Overview

This project demonstrates how to secure cloud storage using Amazon Simple Storage Service (Amazon S3).

The aim is to understand cloud storage security and implement security controls to protect stored data from unauthorized access.

 OBJECTIVES 

- Create and configure an Amazon S3 bucket.
- Implement security controls.
- Enable default encryption.
- Block public access.
- Test access permissions.

TOOL USED 
- AWS Management Console 
- Chrome for public testing 
- Amazon S3
- Git hub

       IMPLEMENTATION STEPS 
1. AWS account setup: Created an AWS account, logged in to the Management Console and located Amazon S3.
2. Created the bucket: mubarak-cloud-security-lab in Europe(Stockholm) eu-north-1, with Block all public access left on.
3. Reviewed security controls: confirmed Block Public Access, checked default encryption and reviewed the bucket policy.
4. Uploaded a file: created sample.txt (dummy text only) and uploaded it to the bucket.
5. Tested for public access: opened the file's Object URL in an Incognito window, logged out of AWS.
    SECURITY CONTROLS APPLIED
   Security Controls Applied
Control	Status
Block all public access	On
Default encryption	SSE-S3 (AES-256)
Bucket policy	None attached (no access granted beyond my own account)
Public access test	Passed: AccessDenied
Uploaded a file: created sample.txt (dummy text only) and uploaded it to the bucket.
Tested for public access: opened the file's Object URL in an Incognito window, logged out of AWS.
