# Button Component

## Purpose
The **gds-button** and **gds-button-group** tags are used to generate the html output of a GDS button and button group components aligned with GDS guidance. 

[Original component page](https://design-system.service.gov.uk/components/button/) 

---

## C#.NET Tag Helpers

| Tag helpers                |  Description                                   | 
|----------------------------|:----------------------------------------------:|
| gds-button                 | Creates a button HTML body                     | 
| gds-button-group           | Creates a button group HTML body               | 

## Attributes for **gds-button**
| Attribute Name   |  Description                                  | Values                   |
|------------------|:---------------------------------------------:|--------------------------|
| id               | unique element identification                 | Text                     |
| class            | additional stylesheet classes                 | Text                     |
| title            | Description of the element                    | Text                     |
| href             | target url                                    | Text                     |
| target           | target window                                 | Self, Blank, Parent, Top |
| invert-link      | If the back link is with invert colours       | true or false            |

---

## Examples

```html
<gds-back-link id="link-test" invert-link="false" class="test-class" href="#" target="Self" title="Back Link">This is a back link</gds-back-link>
```