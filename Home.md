# Short title

Develop a Swift application with Cloud Object Storage

# Author

* Max Shapiro <maxshapiro32@ibm.com>

# URLs

### Github repo

* https://github.com/IBM/swift-cloud-object-storage-example

# Summary

This code pattern compares the downloading of images from both Cloud Object Storage and a traditional server in a Swift application. In addition, this code pattern is run on an iPhone.

# Technologies

> Provide the broad categories of technology used or demonstrated in your pattern. IBM Developer uses a standard list of essential and trending technologies identified by OMs, editors, and stakeholders. The first technology that you list will be considered the primary technology.

> To view all components see [https://developer.ibm.com/technologies/](https://developer.ibm.com/technologies/).

* Mobile Development
* Object Storage
* Swift

# Description

In this Code Pattern, we will look at comparing downloading Atlantic Hurricane Season images from a traditional server ([Wikipedia](https://en.wikipedia.org/wiki/Atlantic_hurricane_season ) in this case) and Cloud Object Storage on an iPhone.

When the reader has completed this Code Pattern, they will understand how to:

* Create an iOS Swift application
* Incorporate Cloud Object Storage into a Swift application

# Flow

![](https://github.com/IBM/swift-cloud-object-storage-example/blob/master/readme_images/architecture.png)

1. User interacts with the app to start a download of objects (images) from Cloud Object Storage.
2. The app makes the necessary calls to Cloud Object Storage to get the access token, list of bucket objects, and finally the objects (images) themselves.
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

> List any IBM Developer resources that are closely related to this pattern, such as other patterns, blog posts, tutorials, etc..

* [Blog](https://github.com/IBM/swift-cloud-object-storage-example/wiki/blog): Blog written about this code pattern

# Related links

> Provide any non-IBM Developer resources that you need to link to that are NOT components or services

* [Alamofire](https://github.com/Alamofire/Alamofire): Swift HTTP networking library

# Announcement
> Every pattern must have an announcement post that introduces it. The announcement should explain why the pattern is important or useful. The announcement is an invitation to try the pattern; you can expand on why you created the pattern, discuss any challenges that you overcame, or expand on the technologies that you're using.

> *Announcements should be at least 2-3 paragraphs*

