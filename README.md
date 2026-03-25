# TrailLens

## Info

- [App Link](https://very-tired-project-2.web.app/)
- [LucidSpark](https://lucid.app/lucidspark/efbdc8f9-d48d-4787-b2c0-7fa831dff212/edit?invitationId=inv_b3eeaf56-86ec-49b5-be63-04101f93399b)

## Key Features

**Describe the most challenging features you implemented
(one sentence per bullet, maximum 4 bullets):**

- Trail line implementation (figuring out accuracy, smoothing, and drawing the line).
- Real-time weather api data and logic for location based updates to the weather widget.
- Goals and calendar implementation (figuring out cutoffs for goals and proper formatting of dates).
- Camera integration in the hike and ensuring it was smooth and seemless.

Which (if any) device integration(s) does your app support?

- Geolocation (GPS)
- Camera integration
- Offline mode - if you lose signal for a period of time (typically you only have connection at beginning of trail head) the web app will continue attempting the requests until you have signal again (typically when you finish the hike at the trail head).

Which (if any) progressive web app feature(s) does your app support?

- All minimal PWA features (icons)
- Basic caching of the web app (load even when offline)

## Mockup images

TrailLens is a website for tracking hikes and viewing your previous hikes. Our mockup shows all of the main pages and features. We opted for a highly extensible view and are relying on the Beufy (built on top of Bulma) component library to help us easily scale to a desktop view, which is why we did not mock the desktop view.
![CSCI5117 Project 2](https://github.com/csci5117f25/project-2-very-tired-1/blob/main/mockup.svg?raw=true)

## Screenshots of Site

### Home Screen
![](images/image.png)
### Start Hike (Main View)
![](images/image-1.png)
### Start Hike (Camera Preview)
![](images/image-2.png)
### Start Hike (w/Photo Carousel)
![](images/image-3.png)
### Previous Hikes
![](images/image-4.png)
### Individual Hike
![](images/image-5.png)
### Individual Hike (w/Photo)
![](images/image-6.png)
### Calendar
![](images/image-7.png)
### Goals
![](images/image-8.png)

## External Dependencies

- https://www.weather.gov/documentation/services-web-api: weather api used to pull real-time data from tower observations and forecasts.