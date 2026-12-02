---
title: RupAudio Website
publishDate: 2026-08-30 00:00:00
img: /assets/RupAudio-Logo.png
img_alt: RupAudio logo with the description big stories for little ears
img_1: /assets/RupAudio-Library.png
img_1_alt: An example of a user's library page on the RupAudio site containing a few books.
description: |
  I designed a website to help parents manage Yoto audio content (music, books, podcasts) for their children. Designed to be compatible with the Yoto hardware!
tags:
  - User Auth
  - Database
  - Web Design
---

*(Check the "RupAudio" repository on my GitHub linked in the header to see project files.)*

## What's it for?

> If a site isn't intuitive, people won't enjoy using it!

Many young moms across America, including my own sisters, use the durable Yoto audio players to allow their young children to listen to music and stories on a device they can carry around, drop down the stairs, pick at and bite on, and otherwise abuse without worrying about the wear and tear being an issue.

It's a great system, except for the fact that their website for audio content management is not easy to use.

### The Concept

So I set out to design a website from the ground up that parents could use to easily manage their own audio content AND integrate it directly with the Yoto hardware. The main goal was to make the site robust, user-friendly, and visually appealing.

### Where It's At

Using Supabase as a backend database manager, I've enabled user signup and login, as well as password reset functionality.

![Screenshot of the RupAudio login page](/assets/RupAudio-Login.png)

Users can also view and edit their information on the Account Details page, as well as request password resets from here.

![Screenshot of the RupAudio user details page](/assets/RupAudio-User-Details.png)

They can also upload content via an RSS link or direct file upload from their computer or mobile device, as well as provide a comment and select if they'd like the uploaded content to be private or be available to all RupAudio users on the Public Domain page.

![Screenshot of the RupAudio upload page](/assets/RupAudio-Content-Upload.png)

### Future Development

The following are items that I am still working on developing to get the site fully operational:

- Design the Public Domain page and have it prioritize content based on each individual's listening preferences.
- Add a "Need Help?" page ("i" icon in the bottom left) where users can view easy-to-follow instructions on how to use certain features of the site.
- Add a "Got Feedback?" page where users can submit suggestions regarding changes or additional functionality they'd like to see implemented.
