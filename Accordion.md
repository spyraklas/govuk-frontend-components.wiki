# Accordion Component

## Purpose
The **gds-accordion** and **gds-accordion-section** are used to generate the html output of a GDS accordion component aligned with GDS guidance. 

[Original component page](https://design-system.service.gov.uk/components/accordion/) 

---

## C#.NET Tag Helpers

| Tag helpers                |  Description                                | 
|----------------------------|---------------------------------------------|
| gds-accordion              | Creates an accordion body                   | 
| gds-accordion-section      | Creates a section within the accordion body | 

## Attributes for **gds-accordion**
| Attribute Name   |  Description                     | Values            |
|------------------|:--------------------------------:|-------------------|
| id               | unique element identification    | Text              |
| class            | additional stylesheet classes    | Text              |
| title            | Description of the element       | Text              |

## Attributes for **gds-accordion-section**
| Attribute Name   |  Description                                         | Values            |
|------------------|:----------------------------------------------------:|-------------------|
| id               | Unique element identification                        | Text              |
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