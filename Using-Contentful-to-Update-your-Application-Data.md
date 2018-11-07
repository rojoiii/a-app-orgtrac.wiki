## The Main Components of your Contentful Data

The power of OrgTrac and your project using it is the ability to easily create and modify the content that will show in it. We are able to do this using Contentful to create and modify the content we imported from the OrgTrac sample project. There are five major pieces we will use to accomplish the task of converting the data in our applications Contentful space into the data we want in our application. We discuss what the pieces are and how their appear in both Contentful and the application as well as show how all the pieces fit together allowing you to customize your organizations application data.

**The five major pieces are:**
* Assets
* Pages - _Loading, Landing, Main_
* Elements - _Image, Link, Text, YouTube Video_
* Templates - _Article, Contact Info, Location, Profile, Web_
* Reference Link

### Assets
***
The only asset currently available in OrgTrac is an image. You'll be able to upload images in Contentful that can then be used in the Loading Page, Image Element, and Profile Template. While you can upload any size image keep in mind that the application will have to download these images so keep that in mind and choose images that are not too large.

Below is how the Media asset named `Android` looks in Contentful, this is how all assets will appear when adding them. We will walk through this process in more detail in the _Bringing the Pieces Together_ section below.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/contentful_screenshots/contentful_asset_image.png)

### The Loading Page
***
The Loading Page is the first screen that users of your application will see. There should only ever be one Loading Page called `Page - Loading` that was imported into your project from OrgTrac, you should update this Loading Page and never create your own.

Below is how the content named `Page - Loading` looks in Contentful, this is how it appears when modifying it and the associated screen in the Android application. We will walk through the process of editing it in the _Bringing the Pieces Together_ section below.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_page_loading.png)

### The Landing Page
***
The Landing Page is the second screen that users of your application will see and is the default entry point for the rest of the application's screens (Defined by the Main Pages). There should only ever be one Landing Page called `Page - Landing` that was imported into your project from OrgTrac, you should update this Landing Page and never create your own.

Below is how the content named `Page - Landing` looks in Contentful, this is how it appears when modifying it and the associated screen in the Android application. We will walk through the process of editing it in the _Bringing the Pieces Together_ section below.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_page_landing.png)

### The Main Page
***
Main Pages define all screens in the application that are not the Loading or Landing screens and are access through the Landing Page. There is no limit to how many Main Pages you can have but ideally you will have 3-10 pages that way you have enough pages to display information about your organization without providing too many pages which might overwhelm the user. Main Pages are simply a collection of Elements and Templates that will be displayed in the application.

Below is how the content named `Page - Main - All Content` looks in Contentful with the associated screen in the Android application. This is how a Main Page will look when creating or modifying one. We will walk through the process of creating and editing main Pages in the _Bringing the Pieces Together_ section below.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_page_main.png)

### The Elements
***
TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_element_image.png)

TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_element_link.png)

TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_element_text.png)

TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_element_youtube.png)

### The Templates
***
TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_template_article.png)

TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_template_contact.png)

TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_template_location.png)

TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_template_profile.png)

TBD

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_template_web.png)

### The Reference Link
***
TBD

### Bringing the Pieces Together
***
Adding Assets

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/contentful_screenshots/contentful_screen_add_asset.png)

Editing Loading Page Assets

Editing Landing Page Assets

Adding Elements and Templates

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/contentful_screenshots/contentful_screen_add_content.png)

Making Elements and Templates Reference Links

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/updating_content/content_reference.png)

Making Main Pages Using Your Element and Template Reference Links

[**NEXT STEP:** Generating the Signature Certificate and Application Binary](https://github.com/rojoiii/a-app-orgtrac/wiki/Generating-the-Signature-Certificate-and-Application-Binary)
