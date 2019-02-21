### Text

The Text field creates a simple text input option for the block.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.
- **Placeholder Text**: The helper text which appears when the input is empty.
- **Character Limit**: The maximum number of characters allowed to be entered.

#### Template Usage

The API will return a string.

```HTML+PHP
<h3><?php block_field( 'subtitle' ); ?></h3>
```

***

### Textarea

The Textarea field creates a multi-line text input option for the block, suitable for paragraphs.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.
- **Placeholder Text**: The helper text which appears when the input is empty.
- **Character Limit**: The maximum number of characters allowed to be entered.
- **Number of Rows**: The height of the textarea when displayed in the editor.

#### Template Usage

The API will return a string.

```HTML+PHP
<div class="notification">
	<h2>Warning!</h2>
	<p><?php block_field( 'notification-message' ); ?></p>
</div>
```

***

### URL

The URL field creates a simple text input that only accepts valid URLs.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.
- **Placeholder Text**: The helper text which appears when the input is empty.

#### Template Usage

The API will return a string.

```HTML+PHP
<a href="<?php block_field( 'link' ); ?>" />
```

***

### Email

The Email field creates a simple text input that only accepts valid email addresses.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.
- **Placeholder Text**: The helper text which appears when the input is empty.

#### Template Usage

The API will return a string.

```HTML+PHP
<a href="mailto:<?php block_field( 'email_address' ); ?>" />
```

***

### Select

The Select field creates a list-based menu input option for the block.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Choices**: The available items in the list.
    - Enter each choice on a new line.
    - To specify the value and label separately, use this format: `foo : Foo`.
- **Default Value**: The default value for this field when adding the block.
- **Allow multiple choices**: Whether multiple items from the list can be checked.

#### Template Usage

If Allow multiple choices is checked, then the API will return an array. Otherwise, the API will return a string.

With multiple values:

```HTML+PHP
<h2>Featuring:</h2>
<ul>
	<?php foreach ( block_value( 'features' ) as $value ) : ?>
	<li><?php echo $value; ?></li>
	<?php endforeach; ?>
</ul>
```

Without multiple values:

```HTML+PHP
<p>Size: <?php block_field( 'tshirt-size' ); ?></p>
```

***

### Toggle

The Toggle field creates an on / off toggle switch input option for the block.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.

#### Template Usage

The API will return a boolean.

```HTML+PHP
<?php
$class = 'container';
if ( block_value( 'full-width' ) ) {
	echo $class .= ' full-width';
}
<div class="<?php echo $class; ?>">
</div>
?>
```

***

### Range

The Range field creates a number slider input option for the block, suitable for integers.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Minimum value**: The minimum value that can be selected within the range.
- **Maximum value**: The maximum value that can be selected within the range.
- **Step size**: The smallest change possible while moving the slider.
- **Default Value**: The default value for this field when adding the block.

#### Template Usage

The API will return an integer.

```HTML+PHP
<div class="columns">
	<?php for ( $i = 1; $i <= block_value( 'number-of-columns' ); $i++ ) : ?>
	<div class="column">
		<p>Column #<?php echo $i; ?></p>
	</div>
	<?php endfor; ?>
</div>
```

***

### Checkbox

The Checkbox field creates a single checkbox input option for the block.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.

#### Template Usage

The API will return a boolean.

```HTML+PHP
<?php
if ( block_value( 'show-avatar' ) ) {
	echo get_avatar( $email );
}
?>
```

***

### Radio

The Radio field creates a multi-choice input option for the block. Multiple items can not be selected.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Choices**: The available items in the list.
    - Enter each choice on a new line.
    - To specify the value and label separately, use this format: `foo : Foo`.
- **Default Value**: The default value for this field when adding the block.

#### Template Usage

The API will return a string.

```HTML+PHP
<p>Location: <?php block_field( 'location' ); ?></p>
```