THIS FEATURE HAS BEEN DEPRECATED IN FAVOR OF THE CUSTOM FORMS FEATURE IN HOSPITALRUN
One of the features needed for HospitalRun is a way to create and use custom forms in different parts of the application.  As a first step, a component, _custom-form_, has been created.

Usage:
```handlebars
in your template (eg app/patients/edit/template.hbs)
{{custom-form model=model form=formDefinition}}
```
Where `model` is the model to use for storage and `form` is the definition of the form elements.  The form definition is as follows:
* **columns** - number of columns to display - defaults to 1 if not present
* **fields** - field definition of the fields in the form.  The following options are available for the field definition
  * **type** - type of input - valid values are:
    * **checkbox** - One or more checkboxes _each_ tied to an individual model property
    * **radio** - A collection of radio buttons tied to the same model property
    * **select** - A dropdown tied to an individual model property
    * **text** - A text input tied to an individual model property
    * **textarea** - A textarea (larger text input) tied to an individual model property
  * **values** - Used for radio and select field types, defines the values to display
  * **property** - The name of the model attribute to tie this field to.  Unused for checkbox field types.
  * **label** - The label to display for the field
  * **classNames** - optional classnames to apply to the field
  * **includeOtherOption** - For a radio field type should there be an "other" option which allows users to fill in a value instead of picking an existing radio value.  Set to `true` to use this.
  * **otherOptionLabel** - If _includeOtherOption_ is set to true, this specifies what label to display for the "other" field.
  * **checkboxes** - For the checkbox field type, this property defines the individual checkboxes to display.  Each checkbox has the following properties:
    * **label** - The text to display to the right of the checkbox
    * **property** - The name of the model attribute to tie this checkbox to.
  * **prompt** - For the select field type, use this value to specify if there should be an empty value in the dropdown that is either a prompt (eg select a value below) or just an empty value in which case you should specify prompt as: `prompt: ' '`
Here is a sample form definition.
```javascript
{
  "columns": 2,
  "fields": [
    {
      "type": "radio",
      "values": [
        "Homeless",
        "Institution",
        "Owned",
        "Rent",
        "Shared"
      ],
      "property": "livingArrangement",
      "includeOtherOption": true,
      "otherOptionLabel": "Other",
      "label": "Living Arrangement"
    },
    {
      "type": "checkbox",
      "label": "Family Support System",
      "checkboxes": [
        {
          "label": "Family members are living together",
          "property": "familySupport1"
        },
        {
          "label": "Family members listen, care and help one another",
          "property": "familySupport2"
        },
        {
          "label": "Family and closest relatives have open communication",
          "property": "familySupport3"
        },
        {
          "label": "Has relatives around who are responsive to families needs",
          "property": "familySupport4"
        }
      ]
    },
    {
      "colSpan": 2,
      "label": "Assessment/Findings",
      "property": "notes",
      "type": "textarea"
    },
    {
      "type": "text",
      "label": "Recommendation",
      "property": "socialRecommendation"
    },
    {
      "label": "Classification",
      "type": "select",
      "property": "economicClassification",
      "values": [
        "A",
        "B",
        "C1",
        "C2",
        "C3",
        "D"
      ],
      "prompt": " "
    }
  ]
}
```

It is intended that these custom forms are stored in the database using the "option" data model and keyed as follows:
'custom_form_'+`unique name`, eg `custom_form_social` stored to the option model.