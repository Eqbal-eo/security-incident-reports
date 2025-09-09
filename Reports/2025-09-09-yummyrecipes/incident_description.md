# Incident Description: Yummy Recipes Exploit

## Problem Overview
A cybersecurity incident occurred when users attempted to access the website `yummyrecipesforme.com`. 
During their visit, users were prompted to download a file that claimed to provide free recipes. 
After downloading and executing the file, network traffic was redirected to a new website, `greatrecipesforme.com`, indicating malicious activity.

## Key Observations
1. The users' browsers initially sent DNS queries to resolve the IP of `yummyrecipesforme.com`.
2. Once connected over HTTP, users were prompted to download a file.
3. Execution of the downloaded file redirected traffic to `greatrecipesforme.com`.
4. End users' computers were compromised, and the website owner was locked out of the admin account.
