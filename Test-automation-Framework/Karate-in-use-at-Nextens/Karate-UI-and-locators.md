## Useage of locators in Karate UI 
Karate supports a variety of [locators](https://karatelabs.github.io/karate/karate-core/#locators) but we have experienced that useage is sometimes not so easy. This document will give some instructions and examples how you can use them. 

## Karate UI 
First you want to make sure you are using Karate UI. There is a subtile difference between Karate API and Karate UI. For karate UI you need to start you scenario with "Given driver" (Without the []): 
```
Scenario: ID locator
    Given driver '[Your URL]'
```

## Locators
In general you will be useing 3 types of locators: 

- On id 
- xpath
- CSS

### ID locator
Not all HTML elements have a ID, but if they have one this is the most trustworthy way of selecting a HTML element. You can use the dev window of the browser (F12) and look for the element's ID: 
```
<p id="ElementForSelection">This is the element you are looking for and has ID</p>
```
In Karate you can select this element with: 
```
When waitFor('#ElementForSelection')
```
### xpath locator
You can use the dev window of the browser (F12) and seleect the line where the element is located. The right click, copy => copy xpath. The xpath path needs to be pre-fixed with a '/' in Karate for example: 
```
When waitFor('//html/body/div/main/div/p[4]')
```

### CSS locator
The less trustworthy locator is the CSS locator. This is because of someone changes the styling this locator will no longer work. However this is the default locator for Karate. 
You can use the dev window of the browser (F12) and seleect the line where the element is located. The right click, copy => copy locator. CSS locator does not need a pre-fix in Karate for example: 
```
When waitFor('body > div > main > div > p:nth-child(5)')
```

## Reference feature file
I will include this reference feature file for completeness. I have used a local created website for testing.
```
Feature: Check the Index page of the website

Scenario: ID locator
    Given driver 'http://localhost:5201'

    # In the browser: check to see the ID value and you need to prefix with '#' in Karate 
    When waitFor('#ElementForSelection')
    And waitForText('#ElementForSelection', 'This is the element you are looking for and has ID')
    
  Scenario: Xpath locator
    Given driver 'http://localhost:5201'

    # In the browser: copy Xpath and you need to prefix with '/' in Karate 
    When waitFor('//html/body/div/main/div/p[4]')
    And waitForText('//html/body/div/main/div/p[4]', 'This is the element you are looking for and has no ID')
  

  Scenario: CSS locator
    Given driver 'http://localhost:5201'

    # In the browser: copy selector and you need no prefix for CSS selectors in Karate 
    When waitFor('body > div > main > div > p:nth-child(5)')
    And waitForText('body > div > main > div > p:nth-child(5)', 'This is the element you are looking for and has no ID')

```