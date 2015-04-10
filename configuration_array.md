# Configuration array
This page describes the configuration array passed to lc-wpgenconf.

## Structure
### Main array
`title` : string, the main title of the configuration  
`repeater` : boolean, if true, multiple configurations can be set in the admin page, using the same description  
`sections` : array, an associative array of `section` elements. The key is the identifier of the section.  

### Section
`title` : string, the title of the section  
`condition` : a `field` element. It will be displayed first and its value will be used to determine which fields are displayed.
`fields` : an associative array of `field` elements. The key is the identifier of the field.  

### Field
`label` : string, the label of the field  
`type` : string, the type of field (`text`, `dropdown`, `checkbox`, `category`)  
`default_value` : any, the default value of the field  
`condition` : any, the value of the condition field to display this field. If not set, field is always shown.  
`explanation` : string, a subtext to provide additional informations on the field.  
`values` : array, only for the `dropdown` type, an associative array of values for the dropdown list. The key is the actual value of the dropdown element, the value is the text displayed.  

## Fill-the-blanks sample
```
$conf = array(
  'title' = 'Sample configuration',
  'repeater' => true,
  'sections' => array(
    'section1' => array(
      'title' => 'Section one',
      'condition' => array(
        'label' => 'Condition field',
        'type' => 'dropdown',
        'values' => array('checkboxes' => 'Only Checkboxes', 'texts' => 'Only texts'),
        'default_value' => 'texts',
      ), //'condition'
      'fields' => array(
        'chkbox1' => array(
          'label' => 'First checkbox',
          'type' => 'checkbox',
          'condtion' => 'checkboxes',
          'default_vaue' => true,
        ), //chkbox1
        'chkbox2' => array(
          'label' => 'Second checkbox',
          'type' => 'checkbox',
          'condtion' => 'checkboxes',
          'default_vaue' => false,
          'explanataion' => 'A checkbox is nice for true/false values...',
        ), //chkbox2
        'text1' => array(
          'label' => 'First text',
          'type' => 'text',
          'condtion' => 'texts',
        ), //text1
      ), //fields
    ), //'section1'
    'section2' => array(
      'title' => 'Section two',
      'fields' => array(
        'cat' => array(
          'label' => 'Categories of your blog',
          'type' => 'category',
        ), //cat
      ), //fields
    ), //'section2'
  ), //'sections'
);
```

