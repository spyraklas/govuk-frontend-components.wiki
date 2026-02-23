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

## Attributes for **gds-button-group**
| Attribute Name   |  Description                                  | Values                   |
|------------------|:---------------------------------------------:|--------------------------|
| id               | unique element identification                 | Text                     |
| class            | additional stylesheet classes                 | Text                     |
| title            | Description of the element                    | Text                     |


## Attributes for **gds-button**
| Attribute Name   |  Description                                  | Values                                                |
|----------------------|:---------------------------------------------:|-------------------------------------------------------|
| id                   | unique element identification                 | Text                                                  |
| name                 | form element identification                   | Text                                                  |
| class                | additional stylesheet classes                 | Text                                                  |
| title                | Description of the element                    | Text                                                  |
| href                 | target url needed only if is type link button | Text                                                  |
| target               | target window, needed for a link button only  | Self, Blank, Parent, Top                              |
| button-type          | GDS button type                               | Submit, Button, Reset, Link                           |
| button-style         | GDS button style                              | Primary, Start, Secondary, Warning, Inverse, Disabled |
| prevent-double-click | prevent user from double click the button     | true or false                                         |

---

## Examples

```html
<!-- Group Button -->
<gds-button-group id="test-button-group" title="a button group">
	<gds-button id="submit-button" name="submit-button" button-type="Submit" title="Submit Button">Submit</gds-button>
	<gds-button id="cancel-button" name="cancel-button" button-type="Button" button-style="Secondary" title="Cancel Button">Cancel</gds-button>
</gds-button-group>

<!-- Button -->
<gds-button id="default-button" name="default-button" button-type="Button" button-style="Primary" title="Default Button">Default Button</gds-button>

<!-- Link Start Button -->
<gds-button id="link-button" href="#" target="Self" button-type="Link" button-style="Primary" title="Link Button">Link Button</gds-button>

<!-- Submit Button -->
<gds-button id="submit-button" name="submit-button" button-type="Submit" button-style="Primary" title="Submit Button">Submit button</gds-button>

```