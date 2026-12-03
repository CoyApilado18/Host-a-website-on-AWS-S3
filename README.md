<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Host a Website on Amazon S3

**Project Link:** [View Project](https://nextwork.ai/projects/70e2d059-31ab-5f67-8c58-f5edbd451140)

**Author:** Emmanuel Apilado

---

## Introducing Today's Project!

### Project overview

Websites are run by pictures and files. In this project, I will demonstrate how to host pictures and files by uploading them in AWS S3 needed for my website.

### Tools and concepts

Services I used were S3 Bucket. Key concepts I learnt Permission, Hosting static website with Bucket Endpoint URL and Bucket Policies.

### Time, challenges, and wins

This project took me 50mins which includes understanding concepts and permissions hosting a website using S3 Bucket.

### ❤️ Thanks for doing this project!

I chose to do this project today just to refresh my memory on how to host a static website using AWS S3 Bucket. Something that would make learning with NextWork even better is completing my next project on Cloud Security with AWS IAM.

## How I Set Up an S3 Bucket

### What I did in this step

In this step, I'll create an AWS S3 bucket from the AWS console as a storage space to store my pictures and files for my website.

### How long it took to create the bucket

Creating an S3 bucket took me just a minute or two that includes reading and understanding options I ticked in relation to permissions on my S3 bucket.

### Region selection

The Region I picked for my S3 bucket was ca-central-1 as this is nearest to me in Manitoba and best for Canadian data residency with broad service support.

### Understanding bucket name uniqueness

S3 bucket names are globally unique as this means there's no other AWS account in the world can use my bucket's name.

![How I Set Up an S3 Bucket](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_ba6d42ad)

## Upload Website Files to S3

### What I did in this step

In this step, I will download the files (HTML file, images) needed for my website, zip them and upload it to my S3 bucket.

### Files I uploaded

I uploaded two files to my S3 bucket - they were index.html file and the "NextWork - Everyone should be in a job they love\_files" folder with 44 files inside it.

### How the files work together

Both files are necessary for this project as index.html is the source code and "NextWork - Everyone should be in a job they love\_files" contains the images and other codes needed for my website to be published.

![Upload Website Files to S3](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_a265af88)

## Static Website Hosting on S3

### What I did in this step

In this step, I will configure my S3 bucket for static website hosting to make it available on the internet.

### Understanding website hosting

Website hosting is what makes your website public on the internet. Website hosting = storing your HTML file (and the other files for your website) on a web server, so it's accessible online.

### How I enabled website hosting

To enable website hosting with my S3 bucket, I went to the Porperties tab, scroll all the way down to "Static website hosting" \> click edit \> Static website hosting = enabled, Hosting type = Host a static website and input my index.html file name in the Index document field.

### Access Control Lists (ACLs)

An ACL is a way to control who you can allow access to your files in the S3 bucket and what they can do to your files.

![Static Website Hosting on S3](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_c22c54c0)

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once static website is enabled, S3 produces a bucket endpoint URL, which is just like a regular website URL where it let's people visit my S3 bucket's files as a website.

### What I saw when I tested the endpoint

When I first visited the bucket endpoint URL, I saw 403 Forbidden error. The reason for this error is because the objects (HTML files and images) I uploaded are still private thus the default behavior of S3 to keep our account's data secure.

![Bucket Endpoints](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_22ce4daf)

## Success!

### What I did in this step

In this step, I will set the permission of the objects to public the reason why we enable the ACL in step 1. By making the objects public, this will resolve the error for the bucket endpoint URL, thus allowing us to access our files as a website.

### How I resolved the 403 error

To resolve this 403 Forbidden error, in my S3 bucket page, I went to Objects tab, tic the boxes of my objects then went to Actions tab, click on "Make public using ACL".

### ✅ What were the key services and concepts you learnt in this project?

Services I used were S3 Bucket. Key concepts I learnt Permission, Hosting static website with Bucket Endpoint URL and Bucket Policies.

### ✅ How long did it take you to complete this project?

This project took me 50mins which includes understanding concepts and permissions hosting a website using S3 Bucket.

### ❤️ Thanks for doing this project!

I chose to do this project today just to refresh my memory on how to host a static website using AWS S3 Bucket. Something that would make learning with NextWork even better is completing my next project on Cloud Security with AWS IAM.

![Success!](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_5d4474f9)

## Bucket Policies

### What I did in this extension

In this project extension I'll setup a Bucket Policy to stop people from deleting my index.html file and test that policy and make sure that works..

### Understanding bucket policies

An alternative to ACLs are Bucket Bolicies.  Bucket Policies means I can now control more than just who can see/access an object. With bucket policies, I can manage who can delete/change/upload an object in my bucket and much more.  \
Though bucket policies are a bit more advanced since I'm using code in a JSON format, but the level of control I get is much higher compared to using ACL.

![Bucket Policies](https://nextwork.ai/thankful_indigo_wise_blackberry/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_sm2sm2sm)

### What my bucket policy does

My bucket policy does prevent people for deleting my index.html file. I tested this by trying to delete my index.html object and it gave me an error "Failed to delete objects."
