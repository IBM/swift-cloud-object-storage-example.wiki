# Short title

Develop a Swift application with Cloud Object Storage

# Author

* Max Shapiro <maxshapiro32@ibm.com>

# URLs

### Github repo

* https://github.com/IBM/swift-cloud-object-storage-example

# Summary

This code pattern integrates the use of Cloud Object Storage in a Swift application. Cloud Object Storage for a mobile application can be used for data archiving, storage, and backup. In addition, it can also be used as scalable, persistent storage for analytics. In this code pattern, Cloud Object Storage is used for storing images. The Swift (iPhone) application compares the downloading of images from both Cloud Object Storage and a traditional server.

# Technologies

* [Mobile Development](https://developer.ibm.com/technologies/mobile/)
* [Object Storage](https://developer.ibm.com/technologies/object-storage/)
* [Swift](https://developer.ibm.com/technologies/swift/)

# Description

This code pattern compares downloading Atlantic Hurricane Season images from a traditional server (([Wikipedia](https://en.wikipedia.org/wiki/Atlantic_hurricane_season) in this example) and [Cloud Object Storage](https://www.ibm.com/cloud/object-storage) on an iPhone. The images are stored in Cloud Object Storage as objects in one bucket and a compressed file archive in another bucket.
When you complete this code pattern, you learn the following skills:
Create an iOS Swift application.
Incorporate Cloud Object Storage into a Swift application.

# Flow

![](https://github.com/IBM/swift-cloud-object-storage-example/blob/master/readme_images/architecture.png)

1. User interacts with the app to start a download of objects (images) from Cloud Object Storage.
2. The app makes the necessary calls to Cloud Object Storage to get the access token, list of bucket objects, and download the objects (images).
3. The images are downloaded and displayed on the app to the user.

# Instructions

> Find the detailed steps for this pattern in the [readme file](https://github.com/IBM/swift-cloud-object-storage-example/blob/master/README.md). The steps will show you how to:

1. Clone the repo
2. Install developer tools
3. Install dependencies
4. Create Cloud Object Storage Buckets
5. Run in Xcode

# Components and services

* IBM Cloud
* Cloud Object Storage

# Runtimes

* Swift

# Related IBM Developer content

* [Blog](https://github.com/IBM/swift-cloud-object-storage-example/wiki/Blog): Blog written about this code pattern

# Related links

* [CocoaPods](https://cocoapods.org): Swift dependency manager
* [Alamofire](https://github.com/Alamofire/Alamofire): Swift HTTP networking library

# Announcement

This code pattern incorporates Cloud Object Storage into a Swift application. This is beneficial for apps that need to handle and store unstructured data. Developers that are looking at incorporating Cloud Object Storage in their apps can use this code pattern as a guide on how to include Cloud Object Storage. 

The app for this code pattern compares downloading Atlantic Hurricane Season images from a traditional server ([Wikipedia](https://en.wikipedia.org/wiki/Atlantic_hurricane_season ) in this case) and [Cloud Object Storage](https://www.ibm.com/cloud/object-storage) on an iPhone. The images are stored in Cloud Object Storage as objects in one Bucket and a Zip archive in another Bucket. 