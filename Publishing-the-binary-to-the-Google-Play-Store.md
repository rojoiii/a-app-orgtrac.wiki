We are finally at the last step, publishing the application to the Google Play Store. At this point there are a few things you need to insure you have ready. First is you will want to log into your Google account and go to the [Google Play Console](https://play.google.com/apps/publish) where we will be walking through the process of creating a Google Play Store listing and uploading our signed binary file.

This is quite a long process and will take some time to complete but we will walk through each step. Now, let's get to it!

### Pulblishing in the Google Play Store
***
When we log into the Google Play Console for the first time we'll land on the default Dashboard landing page. To get the process started we will click _PUBLISH AN ANDROID APP ON GOOGLE PLAY_.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_01.png)

This will cause a the **Create application** dialog to show. Leave the _Default language_ as is. The _Title_ field is what will be displayed in the Google Play Store as the name of your application. Simply enter what you wish to use and click _CREATE_.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_02.png)

Now you will be taken to the **Store listing** section of the Google Play Console. You'll notice that the value you entered on the **Create application** dialog is populated in the _Title_ field here. Enter your application's _Short description_ and _Full description_.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_03.png)

We will now need to scroll until we are able to see the _Graphic Assets_ sub-section. Within this section we will upload a minimum of two _Screenshots_ of the application, a _Hi-res icon_, and a _Feature Graphic_. Follow the directions [here](https://developer.android.com/studio/debug/am-screenshot) to create the screenshots. I recommend you take a screenshot of the Landing Page and up to 7 screenshots of the most interesting/useful Main Pages. You are free to create the graphics for the _Hi-res icon_ and _Feature Graphic_. Within the project directory I have created a template images for both that you can modify and save as well as a default template for both. These can be found under `[Project Directory]/images/store/`. The template images are named `hi_res_icon.png` and `feature_graphic.png`. The default images are named `hi_res_icon_android.png` and `feature_graphic_android.png`. You will also notice there are two screenshot examples, `screenshot_landing_screen.png` and `screenshot_main_screen.png`, feel free to use any of these images, including the screenshots, just keep in mind that the screenshots, icon, and feature graphics should match your application. You can change these later.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_04.png)

Once you have created, modified, and/or selected all the required images you should see something like this.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_05.png)

We will now need to scroll until we are able to see the _Categorization_ sub-section, we may need to scroll more to see the _Contact details_ and _Privacy Policy_ sub-sections as well. Under _Categorization_ you will need to select an _Application type_ and _Category_ that best fit your application, since this may change depending on your organization it is up to you to choose the values that best fit. Under _Contact details_ under a _Website_ if you have one and enter an _Email_ that is appropriate. Under _Privacy Policy_ we will simple check _Not Submitting a privacy policy URL at this time_, if you already have one available enter it's URL. Click _SAVE DRAFT_ so we can continue to the next section.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_06.png)

We will now navigate to the **App releases** section. We will want to click the menu 'hamburger' on the upper left to show the sidebar if it is hidden and select _App releases_. Throughout the rest of this wiki page I will keep the sidebar closed, only opening it to navigate between sections, then close it again. You are free to keep it open or close it, simply click the menu 'hamburger' to open/close it as needed.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_07.png)

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_09.png)

Now you will be on the **App releases** section of the Google Play Console. Here we will click _Manage_ under the _Production_ sub-section.

![TBD](https://github.com/rojoiii/a-app-orgtrac/blob/develop/images/publish/publish_10.png)
