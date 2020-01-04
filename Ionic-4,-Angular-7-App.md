`Details on the pages, components, directives, services, etc.`

This app was intended to be a mobile front-end for searching the Patent Animal knowledge graph I built in Neo4j. I wanted to stay roughly within the same coding language so I picked Ionic 4 as my development platform. It would allow me to write in Typescript and JavaScript in the confines of a platform focused on Angular 7. I would be interested in learning Swift some day to build a pure IOS app, but I made the decision early on to focus on TS/JS because it has evolved into a modern performant language that can be used in both the front end and back end. 

_As a side note, I spent a year learning Java and wrote a few Spring programs that loaded data into Neo4j, but I found them to be really slow so I abandoned Java and rewrote the programs in asynchronous Node.js._

## Pages

### Structure of Ionic App
* Tabs
    * I used the **Ionic Tabs** template when creating this app from scratch.
    * The HTML Template is hard-coded to show Home, Title, Description, Claim, and Classification page links
    * The page routing for the Tabs is done in the [tabs.router.module.ts](https://github.com/exitthebox/patent-animal/blob/master/src/app/tabs/tabs.router.module.ts) file
* Side Menu
    * HTML template for this is in the app.component html and ts files. The TS file contains a hard-coded list of the pages contained in the menu. The HTML file loops over the list and displays the page names with their links.
    * Routing for these pages is done in the [app.routing.module.ts](https://github.com/exitthebox/patent-animal/blob/master/src/app/app-routing.module.ts) file. It first routes to the tabs router, then the tabs router links to the page.
* Auth0 is used to along with [CanActivate] to restrict search pages to signed up users.
### Pages
* Home
    * Information about what the app does. Landing page.
* Title
    * Allows users to search title text for key words across the entire data set.
    * The code used for the search bar is repeated  for almost every other search page:

        * `<ion-searchbar
    placeholder="Title Search"
    searchIcon="search"
    debounce="500"
    (ionClear)="clearArray()"
    (ionFocus)="clearArray()"
    (ionChange)="searchTerm$.next($event.target?.value)"
    [(ngModel)]="searchTermInput">`
        * This uses a number of Ionic directives to control its behavior.
            * searchIcon is used to display the magnifying glass icon on the left side of the search bar
            * debounce is used to delay the submission of the text to the Neo4j service for searching by 500 milliseconds. This eliminates the need for a search button to be pressed. 
            * ionClear is fired when the search bar is cleared. It is calling a function that clears the previous search results from the cache.
            * ionFocus is fired when a user clicks into the search bar. It will also call a function to clear the cache.
            * ionChange is fired when text in the field changes. It is throttled by the debounce setting of 500 milliseconds. It sends an observable called searchTerm which contains the text value in the search.
            * ngModel is used to pass the search term for pagination
        * The title page is used throughout the application to display the results list 
* Description
* Claim
* Classification
* Abstract
* Related Attorneys
* Related Patents
* Search by Inventor
* Search by Owner
* Search by Document Number
* Help
* Sign in/out

## Components

## Directives

## Services

## Authentication using Auth0
