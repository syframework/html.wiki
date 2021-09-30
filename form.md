# Form

Form component helps you to build HTML forms.

**Sy\\Component\\Html\\Form** class derives from
Sy\\Component\\Html\\Form\\FieldContainer

![Form diagram](https://github.com/syframework/html/wiki/form/form.png)

## Create a form

You can instantiate Sy\\Component\\Html\\Form class directly:

```php
<?php

use Sy\Component\Html\Form;

$form = new Form();

echo $form;
```

Output result:

```html
<form action="/example_form.php" method="post">
<input name="sy-form-action-trigger" value="form-1" type="hidden" />
</form>
```

Notice that when no action attribute is specified,
$\_SERVER\['REQUEST\_URI'\] variable is used as action URI and a hidden
input is generated in order to catch the submission event.

You can also create a custom class derived from
Sy\\Component\\Html\\Form class. Your form class can define 2 methods:

  - **init**: setup your form in this method
  - **submitAction**: if you don't specify the form action attribute,
    form submission will call this method

For example in ContactForm.php:

```php
<?php
use Sy\Component\Html\Form;

class ContactForm extends Form {

	public function init() {
		// Form configuration here...
	}

	public function submitAction() {
		// Form action here...
	}

}
```

Display the form:

```php
<?php

$contactForm = new ContactForm();

echo $contactForm;
```

Output result:

```html
<form action="/example_form.php" method="post">
<input name="sy-form-action-trigger" value="form-1" type="hidden" />
</form>
```

## Set form attributes

You can set form attributes on instantiation:

```php
<?php
use Sy\Component\Html\Form;

$form = new Form(array(
	'id'      => 'contact_form',
	'class'   => 'contactForm',
	'method'  => 'post',
	'action'  => 'my_action.php',
	'enctype' => 'multipart/form-data',
));

echo $form;
```

You can use setAttribute or setAttributes method:

```php
<?php
require '/path/to/your/syframework/directory/sy.inc.php';

use Sy\Component\Html\Form;

$form = new Form();

// Set form attributes individually
$form->setAttribute('id'     , 'contact_form');
$form->setAttribute('class'  , 'contactForm');
$form->setAttribute('method' , 'post');
$form->setAttribute('action' , 'my_action.php');
$form->setAttribute('enctype', 'multipart/form-data');

// Or set multiple attributes at the same time
$form->setAttributes(array(
	'id'      => 'contact_form',
	'class'   => 'contactForm',
	'method'  => 'post',
	'action'  => 'my_action.php',
	'enctype' => 'multipart/form-data',
));

echo $form;
```

If you use a custom form class:

```php
<?php
use Sy\Component\Html\Form;

class ContactForm extends Form {

	public function init() {
		// Set form attributes individually
		$this->setAttribute('id'     , 'contact_form');
		$this->setAttribute('class'  , 'contactForm');
		$this->setAttribute('method' , 'post');
		$this->setAttribute('action' , 'my_action.php');
		$this->setAttribute('enctype', 'multipart/form-data');

		// Or set multiple attributes at the same time
		$this->setAttributes(array(
			'id'      => 'contact_form',
			'class'   => 'contactForm',
			'method'  => 'post',
			'action'  => 'my_action.php',
			'enctype' => 'multipart/form-data',
		));
	}

	public function submitAction() {
		// As the action attribute is specified, it's useless to implemente this method
	}

}
```

Output result:

```html
<form action="my_action.php" method="post" id="contact_form" class="contactForm" enctype="multipart/form-data">
</form>
```

## Set form options

```php
<?php
use Sy\Component\Html\Form;

class ContactForm extends Form {

	public function init() {
		// Set form attributes individually
		$this->setOption('error-class'  , 'alert-error');
		$this->setOption('success-class', 'alert-success');

		// Or set multiple options at the same time
		$this->setOptions(array(
			'error-class'   => 'alert-error',
			'success-class' => 'alert-success',
		));
	}

	public function submitAction() {
		// Submit actione here...
	}

}
```

### Option keys available

| Key             | Value type | Value description |
| --------------- | ---------- | ----------------- |
| 'error'         | string     | Error message     |
| 'success'       | string     | Success message   |
| 'error-class'   | string     | Error div class   |
| 'success-class' | string     | Success div class |

## Add form elements

Form derives from FieldContainer. Methods available for adding elements
in a form:

  - FieldContainer
    **FieldContainer::[addDiv](Sy/Component/Html/Form/Div)**(\[array
    *$attributes* = array()\])

<!-- end list -->

  - FieldContainer
    **FieldContainer::[addFieldset](Sy/Component/Html/Form/Fieldset)**(\[string
    *$label* = NULL\])

<!-- end list -->

  - Element
    **FieldContainer::[addLabel](Sy/Component/Html/Form/Label)**(string
    *$label* \[, array *$attributes* = array()\])

<!-- end list -->

  - Element
    **FieldContainer::[addButton](Sy/Component/Html/Form/Button)**(string
    *$label* \[, array *$attributes* = array()\])

<!-- end list -->

  - Checkbox
    **FieldContainer::[addCheckbox](Sy/Component/Html/Form/Checkbox)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - CheckboxSet
    **FieldContainer::[addCheckboxSet](Sy/Component/Html/Form/CheckboxSet)**(\[array
    *$checkboxes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addColor](Sy/Component/Html/Form/Color)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addDate](Sy/Component/Html/Form/Date)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addMonth](Sy/Component/Html/Form/Month)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addWeek](Sy/Component/Html/Form/Week)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addTime](Sy/Component/Html/Form/Time)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addDateTime](Sy/Component/Html/Form/DateTime)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addDateTimeLocal](Sy/Component/Html/Form/DateTimeLocal)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addEmail](Sy/Component/Html/Form/Email)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - File
    **FieldContainer::[addFile](Sy/Component/Html/Form/File)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - Hidden
    **FieldContainer::[addHidden](Sy/Component/Html/Form/Hidden)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - Input
    **FieldContainer::[addImage](Sy/Component/Html/Form/Image)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addNumber](Sy/Component/Html/Form/Number)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextInput
    **FieldContainer::[addPassword](Sy/Component/Html/Form/Password)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - Radio
    **FieldContainer::[addRadio](Sy/Component/Html/Form/Radio)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - RadioSet
    **FieldContainer::[addRadioSet](Sy/Component/Html/Form/RadioSet)**(\[array
    *$radios* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addRange](Sy/Component/Html/Form/Range)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - Input
    **FieldContainer::[addReset](Sy/Component/Html/Form/Reset)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - OptionContainer
    **FieldContainer::[addSelect](Sy/Component/Html/Form/Select)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addSearch](Sy/Component/Html/Form/Search)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - Input
    **FieldContainer::[addSubmit](Sy/Component/Html/Form/Submit)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addTel](Sy/Component/Html/Form/Tel)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addTextInput](Sy/Component/Html/Form/Text)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - Textarea
    **FieldContainer::[addTextarea](Sy/Component/Html/Form/Textarea)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

<!-- end list -->

  - TextFillableInput
    **FieldContainer::[addUrl](Sy/Component/Html/Form/Url)**(\[array
    *$attributes* = array() \[, array *$options* = array()\]\])

Most of these methods take 2 optionnal associative arrays in argument.
An attributes array and an options array.  
In the attributes array you can put all html attributes for an element :
id, name, class etc...  
In the options array you can have some extra attributes, in general :
label, required, validator etc...  

And all of these methods will return the added element object.  

For example:

```php
<?php
use Sy\Component\Html\Form;

class ContactForm extends Form {

	public function init() {
		// Form attributes
		$this->setAttribute('id', 'cform');
		$this->setAttribute('name', 'contact_form');

		// Add a text input
		$this->addTextInput(
			array(
				'id'   => 'fname',
				'name' => 'firstname'
			),
			array(
				'label'    => 'Firstname',
				'required' => true
			)
		);

		// Add a text input in another way
		$lastname = $this->addTextInput();
		$lastname->setAttributes(array(
			'id'   => 'lname',
			'name' => 'lastname',
		));
		$lastname->setOptions(array(
			'label'    => 'Lastname',
			'required' => true,
		));

		// Add a text input with email validator
		$this->addTextInput(
			array(
				'id'   => 'mail',
				'name' => 'email'
			),
			array(
				'label'     => 'E-mail',
				'required'  => true,
				'validator' => array('email'),
			)
		);

		// Add a textarea
		$message = $this->addTextarea();
		$message->setAttribute('name', 'message');
		$message->setOption('label', 'Message');
		$message->setOption('required', true);

		// Add a submit button
		$this->addSubmit(array('value' => 'Send'));
	}

	public function submitAction() {
		// Form action here...
	}

}
```

Output result:

```html
<form action="/example_form.php" method="post" id="cform" name="contact_form">
<input name="sy-form-action-trigger" value="form-1" type="hidden" />
<label for="fname">Firstname</label>
<input id="fname" name="firstname" type="text" />
<label for="lname">Lastname</label>
<input id="lname" name="lastname" type="text" />
<label for="mail">E-mail</label>
<input id="mail" name="email" type="text" />
<label>Message</label>
<textarea name="message"></textarea>
<input value="Send" type="submit" />
</form>
```

## Check if a form is valid

After a form submission, you can use **isValid** method to check if all
elements in the form is valid.  
If you want to fill the form, you can use **fill** method.  

Data must be provided to these method, you can use $\_POST or $\_GET or
any other data source.  

A form can have an error/success message that will be shown after the
form validation. And each element can also have an error message.

```php
<?php
use Sy\Component\Html\Form;

class ContactForm extends Form {

	public function init() {
		// Form configuration here...

		// Set error message in a form element
		$this->addTextInput(
			array(
				'id'   => 'fname',
				'name' => 'firstname'
			),
			array(
				'label'    => 'Firstname',
				'required' => true,
				'error'    => 'This field is required',
			)
		);
	}

	public function submitAction() {
		if ($this->isValid($_POST)) {
			// success !

			// Set success message
			$this->setOption('success', 'Message sent successfully');
			// Or use the shortcut
			$this->setSuccess('Message sent successfully');
		} else {
			// failure !

			// Set error message
			$this->setOption('error', 'Please fill the form correctly');
			// Or use the shortcut
			$this->setError('Please fill the form correctly');

			// Fill the form
			$this->fill($_POST);
		}
	}

}
```

Html ouput result if the validation failed

```html
<form action="/example_form.php" method="post">
<div class="error">Please fill the form correctly</div>
<input name="sy-form-action-trigger" value="form-1" type="hidden" />
<label for="fname">Firstname</label>
<span class="error">This field is required</span>
<input id="fname" name="firstname" value="" type="text" />
</form>
```

The form error message will be placed in a div with css class named
error.  
Error message of each form element will be placed in a span with class
named error.

## Validator function

There is a list of validators defined:

  - boolean
  - email
  - float
  - int
  - ip
  - url

You can use your own validation function. A validator function must take
one parameter and must return a boolean.

```php
<?php
use Sy\Component\Html\Form;

// Define your custom validator function
function validate_me($value) {
	return true;
}

class ContactForm extends Form {

	// Define your custom validator method
	private function test($value) {
		return $value != 'test';
	}

	public function init() {
		// Form configuration here...

		// Use predefined validator
		$text = $this->addTextInput();
		$text->addValidator('Sy\Component\Html\Form\email');

		// Use your custom validator
		$text = $this->addTextInput();
		$text->addValidator('validate_me'); // function callback
		$text->addValidator(array($this, 'test')); // method callback
	}

	public function submitAction() {
		// Form action here...
	}

}
```

Notice that validator option is an array, you can put several validator
for one element.

## Form design

### Use CSS for form design

You can use your own CSS and combine it with fieldset or div container
to help you to design your form.  

For example:

```php
<?php
use Sy\Component\Html\Form;

class ContactForm extends Form {

	public function init() {

		// Use a style sheet
		$this->addCssLink('/path/to/your/sheet/style.css');

		// Form attributes
		$this->setAttribute('id', 'cform');
		$this->setAttribute('name', 'contact_form');

		// Add a fieldset with legend
		$fieldset = $this->addFieldset('Contact Form');

		// Add a text input into a div
		$fieldset->addDiv()->addTextInput(
			array(
				'id'    => 'fname',
				'name'  => 'firstname',
			),
			array(
				'label'    => 'Firstname',
				'required' => true,
				'error'    => 'This field is required',
			)
		);

		// Add a text input into a div in another way
		$lastname = $fieldset->addDiv()->addTextIput();
		$lastname->setAttributes(array(
			'id'    => 'lname',
			'name'  => 'lastname',
		));
		$lastname->setOptions(array(
			'label'    => 'Lastname',
			'required' => true,
			'error'    => 'This field is required',
		));

		// Add a text input into a div with email validator
		$fieldset->addDiv()->addTextInput(
			array(
				'id'    => 'mail',
				'name'  => 'email',
			),
			array(
				'label'     => 'E-mail',
				'required'  => true,
				'validator' => array('email'),
				'error'     => 'This must be a valid email address',
			)
		);

		// Add a textarea
		$message = $fieldset->addDiv()->addTextarea();
		$message->setAttribute('name', 'message');
		$message->setOption('label', 'Message');
		$message->setOption('required', true);
		$message->setOption('error', 'Please write a message');

		// Add a submit button
		$fieldset->addDiv(array('class' => 'button'))->addSubmit(array('value' => 'Send'));

	}

	public function submitAction() {
		if ($this->isValid($_POST)) {
			// success !
			$this->setSuccess('Message sent successfully');
		} else {
			// failure !
			$this->setError('Please fill the form correctly');

			// Fill the form
			$this->fill($_POST);
		}
	}

}
```

Output result:

```html
<form action="/example_form.php" method="post" id="cform" name="contact_form">
<input name="sy-form-action-trigger" value="form-1" type="hidden" />
<fieldset>
<legend>Contact Form</legend>
<div>
<label for="fname">Firstname</label>
<input id="fname" name="firstname" type="text" />
</div>
<div>
<label for="lname">Lastname</label>
<input id="lname" name="lastname" type="text" />
</div>
<div>
<label for="mail">E-mail</label>
<input id="mail" name="email" type="text" />
</div>
<div>
<label>Message</label>
<textarea name="message"></textarea>
</div>
<div class="button">
<input value="Send" type="submit" />
</div>
</fieldset>
</form>
```

Apply your CSS, style.css

```css
#cform {
	width: 400px;
	font-family: Arial,Helvetica,sans-serif;
	font-size: 12px;
}

#cform .error {
	color: red;
	text-transform: uppercase;
}

#cform .success {
	color: green;
}

#cform label {
	display: block;
	font-weight: bold;
}

#cform span.error {
	display: block;
}

#cform textarea {
	width: 100%;
	height: 50px;
}

#cform .button {
	text-align: right;
}
```

### Use custom template file

If you really need to make a complicated design, you can use a custom
template file:

```php
<?php
use Sy\Component\Html\Form;

class ContactForm extends Form {

	public function init() {

		// Use a style sheet
		$this->addCssLink('/path/to/your/sheet/style.css');

		// Use a custom template
		$this->setTemplateFile('/path/to/your/file/template.html');

	}

}
```

## Render a form

You have several ways to use your form.  

### Display the form directly

```php
<?php

// Create an instance of your form
$contactForm = new ContactForm();

// You can use render method
$contactForm->render();

// Or echo it !
echo $contactForm;
```

### Use it on your own template file

```php
<?php
require 'path/to/your/sy/install/directory/sy.inc.php';
require 'path/to/your/component/ContactForm.php';

// Create an instance of your form
$contactForm = new ContactForm();
?>
<html>
	<head>
		<title>Contact Form</title>
	</head>
	<body>
		<?php echo $contactForm ?>
	</body>
</html>
```

### Use it on another component like Sy\Component\Html\Page

```php
<?php
use Sy\Component\Html\Page;

$contactForm = new ContactForm();
$page = new Page();
$page->setBody($contactForm);
echo $page;
```

### Use it on a custom component, for example on MyComponent.php

```php
<?php

class MyComponent extends Sy\WebComponent {

	public function __construct() {
		parent::__construct();
		$this->setTemplateFile('MyTemplate.html');
		$this->setComponent('CONTACT_FORM', new ContactForm());
	}

}
```

Template file used by MyComponent: MyTemplate.html

```html
<html>
	<head>
		<title>Contact Form</title>
	</head>
	<body>
		{CONTACT_FORM}
	</body>
</html>
```
