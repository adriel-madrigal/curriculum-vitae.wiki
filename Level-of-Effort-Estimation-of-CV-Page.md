## Curriculum Vitae Design System

## Management
* Browser support
* Branching 
* Release versioning
* CI/CD
* Unit Testing

## Screen dimensions
Each screen will have these supported dimensions
* Mobile phones
* Foldable phones
* Tablets
* Desktop 

## UI Components
This enables the reuse of UI elements
* Curriculum Vitae Material Theme
* Title 
* Embedded videos (YouTube, Drive, etc).
* Side description
* Horizontal Carousel
* Logo Image
* Image with Title
* Scroll Page Horizontal
* Scroll Page Vertical
* Listing Items
* Social Media
* Animation
* Localization (English & Spanish, use of Google Translate?)
* High Contrast

# Curriculum Vitae Page Content
Elements to consider per section
* Android Modules 
* Screen UI (Different size dimensions)
* Page Scrolling Flow
* String content

## Navigation Menu
### Android Module
`:navigation`

### Screen UI
Navigation access to all the page sections

### String Content
`navigation/strings.xml`

## Site Welcome
### Android Module
`:site-welcome`

### Screen UI
1. Site Welcome Screen

### Page Scrolling Flow
* **Current Page:** Site Welcome Screen
  * **Previous Page:** Page start
  * **Scroll To:** None
  * **Next Page:** Work Experience - Insulet
  * **Scroll To:** Down

### String Content
`:site-welcome/strings.xml`

## Work Experience
### Android Module
`:work-experience`

### Screen UI
1. Work Experience Insulet Screen
2. Insulet Projects Worked Screen
3. Insulet Features and Leadership
4. Work Experience Samsung Screen
5. Samsung Projects Worked Screen
6. Samsung Features and Leadership

### Page Scrolling Flow
* **Current Page:** Work Experience Insulet Screen
  * **Previous Page:** Site Welcome Screen
  * **Scroll To:** Up
  * **Next Page:** Insulet Projects Worked Screen
  * **Scroll To:** Right

* **Current Page:** Insulet Projects Worked Screen
  * **Previous Page:** Work Experience Insulet Screen
  * **Scroll To:** Left
  * **Next Page:** Insulet Features and Leadership
  * **Scroll To:** Right

* **Current Page:** Insulet Features and Leadership
  * **Previous Page:** Work Experience Insulet Screen
  * **Scroll To:** Left
  * **Next Page:** Work Experience Samsung Screen
  * **Scroll To:** Down

* **Current Page:** Work Experience Samsung Screen
  * **Previous Page:** Insulet Features and Leadership
  * **Scroll To:** Up
  * **Next Page:** Samsung Projects Worked Screen
  * **Scroll To:** Right

* **Current Page:** Samsung Projects Worked Screen
  * **Previous Page:** Work Experience Samsung Screen
  * **Scroll To:** Left
  * **Next Page:** Samsung Features and Leadership
  * **Scroll To:** Right

* **Current Page:** Samsung Features and Leadership
  * **Previous Page:** Samsung Projects Worked Screen
  * **Scroll To:** Left
  * **Next Page:** Before Moving on
  * **Scroll To:** Down

### String Content
`:work-experience/strings.xml`
