# WPDTRT AUX
**A**ccessibility **U**sability e**X**plorer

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

#### Example

* Post title: Authoring accessible PDFs with Prince
* Tech Type: Authoring Tool
* WCAG SC: 1.3.1, x.n.y
* Other standards: PDF/UA-1
* Rating
  * Features: 2/3
  * Ease-of-use: 2/3
  * Quality of results: 3/3
  * Affordability: 1/3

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

### 3. Test page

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
