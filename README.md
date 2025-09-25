# Carousel001

A React Native library for building interactive listings, carousels, promotions, and feedback forms. Supports both mobile and web.

---

## Installation

1. Clone the repository:

git clone <repo-url>
cd Carousel001


## React Native App Integration Steps

### 1. Initialize a React Native project


npx react-native init CarouselApp --version 0.63.4
cd CarouselApp


### 2. Replace `src` folder

* Copy your `src` folder into the root of the new project.

### 3. Copy `package.json` dependencies

* Merge the dependencies and devDependencies from your `package.json`.
* Run:


npm install


### 4. Add `data.json`

* Place `data.json` in the root or `src` folder (depending on your imports).
* Update import paths in your components if necessary:


import appData from '../data.json';


### 5. Link native modules

* For modules like `react-native-video`, `react-native-linear-gradient`, run:


npx pod-install ios


### 6. Run the app

* iOS:

npx react-native run-ios


* Android:

npx react-native run-android




## Components

### 1. Carousel

* Purpose:  . Horizontal carousel for products, banners, offers.
* Props: 

  * `items`: array of items `{ id, title?, subtitle?, image, action, action_url }`
  * `onCarouselClick(action, action_url)`

---

### 2. Upcoming

*  Purpose:  Show newly launched products or deals.
*  Props: 

  * `data`: `{ hero, countdown?, promoCarousel?, footerSection? }`
  * `onUpcomingNotifyMe(action, action_url)`

---

### 3. BrandPage

*  Purpose:  Display user listings and categories.
*  Props: 

  * `data`: `{ heroImage, navbarTitle?, title?, subtitle?, extraDetails?, categories?, Link?, action?, action_url? }`
  * `onClickProduct(action, action_url)`
  * `onClickProfile(action, action_url)`

---

### 4. Feedback / Survey Page

*  Purpose:  Display multiple questions and collect responses.
*  Props: 

  * `data`: array of questions `{ id, question, options[] }`
  * `onCustomSubmit(answers)`

---

### 5. Price Filter

*  Purpose:  Filter listings by price.
*  Props: 

  * `options`: array of `{ label, value }`
  * `onPriceFilterSelect(selectedPrice)`

---

### 6. Clickable / Promo Page

*  Purpose:  Highlight promotions or new features.
*  Props: 

  * `data`: `{ title, subtitle?, image, action, action_url }`
  * `onClick(action, action_url)`

---

### 7. Posts

*  Purpose:  Interactive listing with ads, wishlist, and chat.
*  Props: 

  * `posts`: array `{ id, image, title?, subtitle?, action, action_url }`
  * `onClickHeart(action, action_url)`
  * `onClickChat(action, action_url)`
  * `onClickOfferBtn(action, action_url)`

---

### 8. Popup Banner

*  Purpose:  Display banner on startup and redirect to deals.
*  Props: 

  * `data`: `{ image, action, action_url }`
  * `onClickBanner(action, action_url)`

---

## Notes

* Components use `useColorScheme` for dark/light theme support.
* Web mocks for LinearGradient and Video are included (`LinearGradient.web.js`, `Video.web.js`).
* Ensure data structure matches expected props for smooth usage.
* All callbacks are optional; default behavior logs actions to console.

