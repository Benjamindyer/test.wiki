>[!info]
>
 >1. _10th May 2023 - Initial Draft_
 > 2. _11th May 2023 - Added some instructions for adding posts _

### Introduction
First, your not an idiot, the Island Labour Party Website can look like a complicated thing. The good news is, it's actually very easy.

![image](https://media.giphy.com/media/SpopD7IQN2gK3qN4jS/giphy.gif)

This document will cover everything you need and go into some of the technical set up (incase someone else ends up looking after the site in the future or I get hit by a bus).

This guide was written by Ben Dyer, if you need to contact me :
- Email: bendyer@gmail.com
- Phone / WhatsApp: 07398468978
- Facebook: https://www.facebook.com/benjamindyer/
- Twitter: @benjamindyer

### General Information about the site
The website is hosted by the Labour Party Campaign Team, it uses a platform called WPEngine running software called Wordpress.

Wordpress is a _content management system_ also known as a CRM. This allows trusted people to access the website and update it. There are two parts to the website:
1. The front end, this is what visitors see when they visit the site
2. The back end, this is where we go to add content

#### Site URL
People can visit the site by going to https://www.islandlabour.org, it should also work by simply visiting https://islandlabour.org but this is currently broken. We are waiting for the campaign team to fix it! 

>[!bug] Known error
>Due to the problems with the islandlabour.org domain some of the Wordpress features are broken when you are logged in. Preview specifically is problematic.

### How to log into Wordpress
To log into the Wordpress backend, you need an account. At the moment the only people that have accounts are myself and Phil Attfield. If you would like an account please contact me and I can get you set up.

To log in please visit: https://www.islandlabour.org/wp-login.php

### How to add content to Wordpress
#### Video
<div style="position: relative; padding-bottom: 85.98726114649682%; height: 0;"><iframe src="https://www.loom.com/embed/a81d43f0c0ef414283dbb34dd37a44da" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen style="position: absolute; top: 0; left: 0; width: 100%; height: 100%;"></iframe></div>

#### Guide

- To create a blog post head to posts on the left hand column, 1 on the image below.
- Clicking posts will show you all of the posts that are live on the site.
- Press the "Add New" button, 2 on the image below

![[Cursor_and_Posts_‹_Isle_of_Wight_Labour_Party_—_WordPress.png]]

- Now you need to add a title (3 in the image below), lets think about SEO: 
  - Every blog title, has to satisfy three main requirements:
    - It contains the keyword you’re targeting for SEO.
    - It gives the reader a reason to click (value).
    - It offers a unique take on the topic.
  - In other words: Keyword + Value + Unique Angle = Great Blog Title.
- To add content to the page you need to add content blocks, to do this you need to press the Add Content button (4 in the image). 
- When you press Add Content, you need to choose the content type, most of the time the best option is "Copy".

link for images: https://unsplash.com/

*Work in progress*

![[Add_a_New_Post_‹_Isle_of_Wight_Labour_Party_—_WordPress.png]]

---
>[!Danger] The following should be considered Confidential
> 
>
>It is very easy to break the website, please do not access the DNS without talking to Ben!

### DNS and Domain Information
This is the nuts and bolts of the website, this is **not** where you go to update website content. No one should really be logging into here without a good reason.

OK, hopefully you read the above warning. 

To log in to manage the domain please visit [https://my.bluehost.com/cgi-bin/cplogin](https://my.bluehost.com/cgi-bin/cplogin)

> Wait, do you really need to do this?

- Username: [islandlabour.org](http://islandlabour.org/)
- Password: _Please Contact Ben or Mark_

The domain is currently owned by Mark Reese, we will need to move this over to a separate account eventually. If you ever need to contact Mark:

- Email: markrees7781@gmail.com
- Mobile / WhatsApp / Signal: 07810800332

#### Current DNS Settings
![[DNS_Zone_Editor_-_islandlabour_org.png]]

TXT @ google-site-verification=W8_tPt6LXHi09ZWdZ34LU0vKrdEjuwD5rl9XFO9qPVM