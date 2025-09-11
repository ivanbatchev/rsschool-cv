# Ivan Batchev

##### Contacts:

:bookmark: Telegram: **[@ivan_batchev](https://t.me/ivan_batchev)**
:email: Email: **batchev.ivan@yandex.ru**
Discord: @ivanbatchev

[![github](https://badgen.net/badge/icon/GitHub?icon=github&label)](https://github.com/ivanbatchev)

#### About me:

A passionate frontend developer with a breadth of experience in different industries.
Having coded front ends from design compositions, willing to learn more every single day.
I derive genuine pleasure from creating user interfaces that are not only functional but also enjoyable for users.
I am consistently working on my professional development, participating in webinars and offline events with industry leaders.
In my free time, I dedicate myself to my family, playing musical instruments, and exploring new destinations.

#### Skills:

- HTML
- CSS
- JavaScript (ES6)
- Chrome DevTools
- React JS Library
- Agile (Scrum)
- git

#### Code Examples:

###### **Replace with Alphabet Position** (codewars solution)

```js
const phrase = "the quick brown fox jumps over the lazy dog"
  .replaceAll(" ", "")
  .split("");
const sortedAlphabet = [...new Set([...phrase])].sort();

const assosiativeObj = {};

sortedAlphabet.map((item, index) => {
  assosiativeObj[item] = index + 1;
});

function alphabetPosition(text) {
  const result = [];
  text
    .replace(/[^a-zа-яё]/gi, "")
    .toLowerCase()
    .split("")
    .map((item) => {
      result.push(assosiativeObj[item]);
    });
  return result.join(" ").toString();
}
```

#### Work Experinece:

- **Datagile (Middle React Developer)**
  _2022 december - now_
  Responsibilities:

  - Developed responsive e-commerce landing pages for clients in various industries.
  - Collaborated closely with clients to comprehend their brand image and target audience.
  - Implemented visually appealing designs using React.
  - Optimized the pages for fast loading and smooth user interactions.
  - Integrated product catalog and filtering functionality to enhance the browsing experience.
  - Resulted in the creation of modern and user-friendly landing pages that effectively showcased clients' products and significantly increased customer engagement.

  ***

- **Insenix Digital (Frontend Engineer)**
  _2022 may - 2023 october_
  Responsibilities:
  - Development and implementation of frontend architecture for a Portuguese language learning application using Next JS.
  - Integration of external APIs and services to provide additional learning resources, such as pronunciation audio guides and tools for memorizing words.
  - Development of localization and internationalization functions to support multiple languages, enabling users from different regions to effectively structure their learning process.
  - Implementation of feature-sliced architecture.
  ***
- **FL Office (Frontend Developer)**
  _2018 april - 2022 march_
  Responsibilities:
  - Development of a Chrome extension using artificial intelligence technologies to enhance email writing.
  - Integration of existing artificial intelligence models for analyzing the content of emails and providing intelligent textual suggestions to users.
  - Integration of the Stripe payment system for providing paid subscription services.
  - Practicing Extreme Programming methodology, including test-driven development and pair programming.

#### Education:

- **Bauman State University (Moscow, Russia)**
  _2018_
  Computer Science

#### Languages:

- **Native:** _Russian_
- **B2 level:** _English_ (First Certificate in English, 2017)
