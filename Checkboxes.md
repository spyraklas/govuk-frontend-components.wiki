# Checkboxes Component

## Purpose
The **gds-checkboxes**, **gds-checkbox-item** and **gds-checkbox-divider** are used to generate the html output of a GDS checkboxes component aligned with GDS guidance. 

[Original component page](https://design-system.service.gov.uk/components/checkboxes/) 

---

## C#.NET Tag Helpers

| Tag helpers                |  Description                                          | 
|----------------------------|-------------------------------------------------------|
| gds-checkboxes             | Creates an checkboxes body                            | 
| gds-checkbox-item          | Creates a checkbox item within the checkboxes body    | 
| gds-checkbox-divider       | Creates a checkbox divider within the checkboxes body | 

## Attributes for **gds-checkboxes**
| Attribute Name   |  Description                              | Values                          |
|------------------|:-----------------------------------------:|---------------------------------|
| id               | unique element identification             | Text                            |
| class            | additional stylesheet classes             | Text                            |
| caption          | caption label for the checkboxes group    | Text                            |
| caption-size     | caption label size                        | ExtraLarge, Large, Medium, Small|
| label-size       | caption label tag type                    | Label, H1, H2, H3, H4, H5, H6   |
| hint             | hint description for the checkboxes group | Text                            |
| hint-class       | hint additional stylesheet classes        | Text                            |
| small            | smaller checkbox fonts                    | true or false                   |

## Attributes for **gds-checkbox-item**
| Attribute Name   |  Description                                         | Values            |
|------------------|:----------------------------------------------------:|-------------------|
| id               | Unique element identification                        | Text              |
| class            | Additional stylesheet classes                        | Text              |
| expanded         | If the section should be always expanded             | true or false     |
| heading-caption  | The heading caption of the accordion section         | Text              |
| summary-caption  | The summary caption of the accordion section         | Text              |

## Attributes for **gds-checkbox-divider**
| Attribute Name   |  Description                                         | Values            |
|------------------|:----------------------------------------------------:|-------------------|
| name             | Unique element identification                        | Text              |
| class            | Additional stylesheet classes                        | Text              |
| expanded         | If the section should be always expanded             | true or false     |
| heading-caption  | The heading caption of the accordion section         | Text              |
| summary-caption  | The summary caption of the accordion section         | Text              |

---

## Examples

```html
<gds-accordion id="test-accordion" class="accordion-test-class" title="Test Accordion">
	<gds-accordion-section id="test-accordion-item" heading-caption="Section 1" summary-caption="Accordion section 1 summary" title="Test Accordion Section 1">
		<p>This is the content of the first accordion section.</p>
	</gds-accordion-section>
	<gds-accordion-section id="test-accordion-item-2" expanded="true" heading-caption="Section 2" summary-caption="Accordion section 2 summary" title="Test Accordion Section 2">
		<p>This is the content of the second accordion section.</p>
		<gds-button id="test-accordion-button" type="Button" title="Test Button">Test Button</gds-button>
	</gds-accordion-section>
</gds-accordion>
```