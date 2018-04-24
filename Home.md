# Nullable.Software Development Project Wiki

## TODO List

1. UI quirks - https://imgur.com/a/JTb58 = **Completed**
2. Add contact form (CSRF filters & Captcha) - **Completed**
3. Change graphics - **Completed**
4. Email sending functionality - **Completed**
5. Remove all remote imports - js, css, img, etc. (host [nearly] everything locally) add [**integrity hashes**](https://blog.compass-security.com/2015/12/subresource-integrity-html-attribute/) to all = **Completed**
6. "Learn" section = Embed blog posts dynamically - use feeds from the public [**api**](https://developers.google.com/blogger/docs/3.0/reference/posts/list) - **Completed**

## To Know

* Static Assets
  * The [**resource**](https://github.com/0x9090/NullableSoftware/tree/master/src/main/resources) folder houses all static assets, the public web directory is [**www**](https://github.com/0x9090/NullableSoftware/tree/master/src/main/resources/www), and there is an html [**templates**](https://github.com/0x9090/NullableSoftware/tree/master/src/main/resources/nullable/software/views) folder
* Blogger
  * blogID=4736130076762882379
  * Blogger [API Playground](https://developers.google.com/apis-explorer/#p/blogger/v3/)
  * Javascript [Google Client Library](https://developers.google.com/blogger/docs/3.0/libraries)
  * API Call = https://developers.google.com/apis-explorer/#p/blogger/v3/blogger.posts.list?blogId=4736130076762882379


## Preview
![](https://i.imgur.com/8SjEaTF.png)