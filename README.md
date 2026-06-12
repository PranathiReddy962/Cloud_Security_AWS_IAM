<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-iam)



---

![Image](http://learn.nextwork.org/affectionate_maroon_optimistic_spider/uploads/aws-security-iam_1c864649)

---

## Introducing Today's Project!

### Project overview

In this project, I am going to learn about the Amazon Identity and Access Management (IAM) service. I will launch an EC2 instance and then control who has access to it by creating IAM policies and user groups.

### Tools and concepts

The AWS services I used in this project were Amazon EC2 and AWS Identity and Access Management (IAM).

The key concepts I learned include what EC2 instances are, how to create and manage them, and how they can be used as virtual servers in the cloud. I also learned about IAM users, IAM groups, and IAM policies, including why they are important for managing access and security in AWS. In addition, I learned how to create and test IAM policies using the IAM Policy Simulator, as well as how to create an Account Alias to simplify the AWS sign-in process.

### Project reflection

This project took me approximately 2 hours to complete. It was most rewarding to create and test the IAM policy successfully and see how AWS security controls can be used to protect production resources while still allowing access to development resources.

---

## Tags

### What I did in this step

In this step, I will launch two Amazon EC2 instances to increase the computing power of the website.

### Understanding tags

Tags are key-value labels that can be attached to AWS resources for organization and management. They help identify and group related resources, track costs through cost allocation, and apply policies based on factors like environment.

### My tag configuration

The tag I’ve used on my EC2 instances is called Env which is environment.The value I’ve assigned for my instances are production and development.

![Image](http://learn.nextwork.org/affectionate_maroon_optimistic_spider/uploads/aws-security-iam_2e0e5a5d)

---

## IAM Policies

### What I did in this step

In this step, I will create an IAM policy that grants access to the development EC2 instance while restricting access to the production instance. This helps prevent accidental changes from being deployed to the production environment while testing and developing new features.


### Understanding IAM policies

IAM policies are sets of rules that define who can do what with AWS resources. They are used to set permissions for IAM users, groups, or roles by specifying which actions are allowed or denied on specific AWS resources.

### The policy I set up

For this project, I’ve set up a policy using JSON method.

### Policy effect

I’ve created a policy that allows the policy holder to have permission to do anything they want to any instance tagged with "development" . They can also see information for any instance but they are denied access to creating an deleting tags for any instance.

### Understanding Effect, Action, and Resource

The Effect element in a JSON policy specifies whether the policy allows or denies a particular action.

The Action element defines the list of actions that the policy allows or denies.

The Resource element specifies the resources to which the policy applies.

---

## My JSON Policy

![Image](http://learn.nextwork.org/affectionate_maroon_optimistic_spider/uploads/aws-security-iam_1c864649)

---

## Account Alias

### What I did in this step

In this step, I will simplify user access to my AWS account by creating an Account Alias for the sign-in URL.

### Understanding account aliases

An Account Alias is a user-friendly nickname for an AWS account. Instead of using a long AWS Account ID, users can sign in using the account alias as part of the AWS sign-in URL.

### Setting up my account alias

Creating an Account Alias took less than a minute. My new AWS Management Console sign-in URL is https://nextwork-alias-pranathi.signin.aws.amazon.com/console, which is much easier to remember than the default URL that uses the AWS Account ID.

![Image](http://learn.nextwork.org/affectionate_maroon_optimistic_spider/uploads/aws-security-iam_0eb4439b)

---

## IAM Users and User Groups

### What I did in this step

In this step, I will set up a dedicated IAM group to manage all intern permissions from one place. I will also create a dedicated IAM user for the new intern so they can securely sign in to the AWS account.

We do this because we do not want to share our account credentials directly with interns. Our account has access to sensitive resources, including the production environment, which interns should not be allowed to access.

### Understanding user groups

IAM user groups are collections of IAM users. They make it easier to manage permissions for multiple users at once by allowing policies to be attached to the group instead of assigning permissions to each user individually.

### Attaching policies to user groups

I attached the policy I created to this user group, which means any user created inside this group will automatically get the permissions attached to NextWorkDevEnvironmentPolicy IAM policy.

### Understanding IAM users

 IAM users are the people that will get access to your resources or AWS account, whereas user groups are the collections or folders of users for easier user management.

---

## Logging in as an IAM User

### Sharing sign-in details

The first option is to email the sign-in instructions to the user. The second option is to download a .csv file that contains the user's sign-in details.

### Observations from the IAM user dashboard

Once I logged in as the IAM user, I noticed that access to many sections of the AWS Management Console was denied. This was expected because the IAM user had been granted permissions only for the development EC2 instance.

![Image](http://learn.nextwork.org/affectionate_maroon_optimistic_spider/uploads/aws-security-iam_6f2ab446)

---

## Testing IAM Policies

### What I did in this step

In this step, I will log in as the intern IAM user and test access to the development and production instances because I need to confirm that the assigned permissions are applied correctly and that access to the production environment is restricted.

### Testing policy actions

I tested my JSON IAM policy by attempting to stop the production instance, which was outside the scope of the policy. As expected, the action was denied and an error was returned. I then tried to stop the development instance, which was within the scope of the policy, and the action was completed successfully.

### Stopping the production instance

When we tried to stop the production instance, we received an error. This happened because the production instance was tagged with the production label, which was outside the scope of the permissions defined in our IAM policy.

![Image](http://learn.nextwork.org/affectionate_maroon_optimistic_spider/uploads/aws-security-iam_0e7a9d6a)

### Stopping the development instance

Next, I attempted to stop the development instance, and it was successfully stopped. This was because the development instance was within the scope of our IAM policy, which granted the necessary permissions to perform that action.

![Image](http://learn.nextwork.org/affectionate_maroon_optimistic_spider/uploads/aws-security-iam_1811801c)

---

## IAM Policy Simulator

To extend my project, I am going to test user permissions more quickly and efficiently by using the IAM Policy Simulator. I am doing this because stopping the development instance each time I want to test permissions could be disruptive to other users who may be using it.

### Understanding the IAM Policy Simulator

The IAM Policy Simulator is a tool that allows us to simulate actions and test permission settings by specifying a particular IAM user, group, or role, along with the action we want to evaluate. It is useful for saving time when testing permissions and provides a more efficient way to verify access rights without affecting real AWS resources.

### How I used the simulator

Initially, the IAM Policy Simulator showed that the StopInstances action was denied because the simulation was run against all resources (*). However, my IAM policy only allows the action on EC2 instances tagged with Env = development. After updating the Instance field to development and running the simulation again, the StopInstances action was allowed.

![Image](http://learn.nextwork.org/affectionate_maroon_optimistic_spider/uploads/aws-security-iam_069d8a621)

---

---
