## Audit
Analyzing a web page, site, or app to see how well it meets a set of Checks.

## Check
A testable statement about content or elements on a web page, site, or app

## Checklist
A set/list of Checks

## Issue
A status of how well a check has been met on a page state and an optional description about the status

## Page
A container for the page states. It's expected that a page will map to a web page. In practice, you can use pages to represent any grouping of states you want to test. For example, a "page" could represent a component that has several states, or if you have several components, each with only one state, you could create a page called "Components" and then create page states for each individual component.

## Page State
A specific version of a web page. When you create a new page, you get a default "Initial" page state that's intended to represent the state of the page at load time. But you use them however you want. Issues are created relative to page states; not to pages.