# Accordion Component

[Original component page](https://design-system.service.gov.uk/components/accordion/)

## Purpose
Brief summary of what this component does and when to use it, aligned with GDS guidance. 🔹  (For canonical behaviour and latest guidance, see the link above.) 

---

## C#.NET Tag Helpers

| Tag helpers                |  Description                                | 
|----------------------------|---------------------------------------------|
| gds-accordion              | Creates an Accordion body                   | 
| gds-accordion-section      | Creates a section within the accordion body | 

## Attributes for **<gds-accordion>**
| Attribute Name   |  Description                     | Values            |
|------------------|:--------------------------------:|-------------------|
| id               | unique element identification    | Text              |
| class            | additional stylesheet classes    | Text              |
| title            | Description of the element       | Text              |

## Attributes for **<gds-accordion-section>**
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
<span>test</span>
```