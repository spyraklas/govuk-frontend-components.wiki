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
| name             | form element identification                          | Text              |
| class            | Additional stylesheet classes                        | Text              |
| caption          | caption label for the checkbox                       | Text              |
| hint             | hint description for the checkbox                    | Text              |
| checked          | If checkbox is checked or not                        | true or false     |
| disabled         | If checkbox is disabled or not                       | true or false     |

## Attributes for **gds-checkbox-divider**
| Attribute Name   |  Description                                         | Values            |
|------------------|:----------------------------------------------------:|-------------------|
| id               | Unique element identification                        | Text              |
| class            | Additional stylesheet classes                        | Text              |

---

## Examples

```html
<gds-checkboxes id="CheckboxesTest" class="test-class" model-state="@ViewBag.ModelState" caption="Test Checkboxes Group" caption-size="Medium" label-type="Label" hint="Test Checkboxes Hint" hint-class="hint-test-class">

	<gds-checkbox-item name="Checkbox1" class="checkbox-test-class" checked="@Model.Checkbox1" caption="Test checkbox 1" hint="hint for checkbox 1">
		<p class="govuk-body">This is a contitional HTML content for checkbox 1</p>
	</gds-checkbox-item>

	<gds-checkbox-item name="Checkbox2" class="checkbox-test-class2" checked="@Model.Checkbox2" caption="Test checkbox 2" hint="hint for checkbox 2">
		<p class="govuk-body">This is a contitional HTML content for checkbox 2</p><br />
		<gds-button id="GoToButton" href="/Home/Button" target="Self" button-style="Primary" button-type="Link">Go to button page</gds-button>
	</gds-checkbox-item>

	<gds-checkbox-divider id="test-divider" class="test-class-divider">
		<p class="govuk-body">or</p>
	</gds-checkbox-divider>

	<gds-checkbox-item name="Checkbox3" class="checkbox-test-class3" checked="@Model.Checkbox3" caption="Test checkbox 3" hint="hint for checkbox 3">
	</gds-checkbox-item>
</gds-checkboxes>
```