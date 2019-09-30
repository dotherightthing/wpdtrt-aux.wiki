# DTRT AUX

## Goals

### 1. Categorise blog posts for later searching/filtering

Taxonomies to categorise authored site/blog content and provide lots of contextual information to post readers via 'see also' lists/links:

* Guidelines
  * WCAG
  * PDF/UA (The Matterhorn Protocol 1.02)
* WCAG
  * Version (1.0, 2.0, 2.1, 2.n)
  * Conformance Level (A, AA, AAA)
  * Principle (P/O/U/R)
  * Guideline
  * Success Criteria (multi-select)
* Post category
  * Review
  * Authoring Technique
  * Testing Technique
  * Resource (link/video/podcast)
  * Quote
  * Opinion
  * Glossary term
  * Rating, because..
* Tool type
  * Authoring tool
  * Assistive technology
  * Non-assistive technology
* Tag
  * Product X
  * Blogger Y
  * YouTube
* Country Laws
  * NZ Web Standards
  * US Section 508
* Impact
  * Low
  * Medium
  * High
* Device
  * iPhone
  * iPad
  * Windows laptop
  * Windows netbook
  * Android
* Browser
  * Chrome
  * Firefox
  * Safari
  * etc
* Assistive Technologies
  * VoiceOver
  * NVDA
  * Switch
  * JAWS
  * TalkBack
  * Narrator
* Audience
  * Blind
  * Deaf-Blind
  * Aged
  * Busy
  * Deaf
  * Mobile
  * Learning difficulties
  * Dementia
  * Developer
* Test type:
  * Automated
  * Semi-automated
  * Human
* Test accuracy
  * High
  * Medium
  * Low

### 2. Visual Search

React app providing a multitude of filters:

* view all SC in a table
* filter table by P/O/U/R
* filter table by Guideline
* filter table by SC
* filter table by related SC
* filter table by assistive technology
* filter table by authoring software
* master table page
* contextual table on post
* ability to morph between them
* bookmark state (routing)
* tooltips to save space
* just show SC counts
* just show test counts
* show icons instead of text (good for apps)

### 3. Test/Recipe page (could be a separate plugin)

React app providing different page modes:

* test mode
  * everything except the test area is `aria-hidden`
  * step by step form where you can add steps
  * field and controls to enter and categorise results from the screen reader, on windows/macos/android/ios
  * access to the taxonomies
* results mode
  * nothing is `aria-hidden`
  * form is replaced by results table
  * share link
  * access to the taxonomies

### Technology

* React
* ES6
* HTML5
* WAI-ARIA

---

### Examples

#### Categorised Post

* Post title: Authoring accessible PDFs with Prince
* Tech Type: Authoring Tool
* WCAG SC: 1.3.1, x.n.y
* Other standards: PDF/UA-1
* Rating
  * Features: 2/3
  * Ease-of-use: 2/3
  * Quality of results: 3/3
  * Affordability: 1/3

#### WCAG SC page

* SC: 1.2.3 Make Foo Barable
* Load test X
* Load results from Project Y (admin only)
* Failure affects people with: [Audience]
* Difficulty: Hard

#### Test page with steps

* Post title: Testing headings on VoiceOver (iOS)
* Summary: VoiceOver is a Screen Reader developed by Apple. It ships with both MacOS and iOS and works with multiple inputs including keyboard, touchscreen, single and multi button switches.
* AT: VoiceOver
* Device: iPhone (OS: iOS, Browser: Safari, Version: Select)
* Goal: Test that headings are exposed to AT and make sense out of context
* Guidelines: WCAG
* WCAG: SC 1.2.3
* Steps/Results:
  1. Launch VoiceOver
  2. Place two fingers on the screen and turn an invisible knob
  3. Turn until 'headings' are announced
  4. The headings are announced
  5. The headings are in the correct order
  6. The purpose of each heading is clear
  7. Double-tap the screen to jump to the heading
  8. The content following the heading relates to the heading text
* Related concepts: Scanning
* Adaptive Strategies (Heuristics): ...
* Testing tricks:
  1. Go for a walk and try to use the app without looking at your phone (see post >)
  2. Keep a Testing Towel by your desk, to cover your monitor
* Reality Check: This technique is popular with 75% of surveyed users (4)
