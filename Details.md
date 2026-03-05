# Details Component

## Purpose
The **gds-details** used to generate the html output of a GDS details component aligned with GDS guidance. 

[Original component page](https://design-system.service.gov.uk/components/details/) 

---

## C#.NET Tag Helpers

| Tag helpers                |  Description                                | 
|----------------------------|---------------------------------------------|
| gds-details                | Creates a GDS details html body             | 

## Attributes for **gds-details**
| Attribute Name   |  Description                                  | Values                   |
|------------------|:---------------------------------------------:|--------------------------|
| id               | unique element identification                 | Text                     |
| class            | additional stylesheet classes                 | Text                     |
| caption          | details title link                            | Text                     |

---

## Examples

```html
<gds-details id="test-details" class="test-details-class" caption="This is a detail test GDS component">
	<p class="govuk-body">
		Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
		Donec suscipit auctor dui, sed efficitur ligula. 
		Donec a nunc ac nisl efficitur convallis. 
		Donec eget odio a enim efficitur commodo. 
		Donec sed nisi id enim efficitur fermentum. 
		Donec sed nisi id enim efficitur fermentum.
	</p>
</gds-details>
```