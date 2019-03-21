## Fields
- [Text](#text)
- [Textarea](#textarea)
- [URL](#url)
- [Email](#email)
- [Number](#number)
- [Color](#color)
- [Image](#image)
- [Select](#select)
- [Multi-Select](#multi-select)
- [Toggle](#toggle)
- [Range](#range)
- [Checkbox](#checkbox)
- [Radio](#radio)

### Text
<a name="text" />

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
<a name="textarea" />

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
<a name="url" />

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
<a name="email" />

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

### Number
<a name="number" />

The Number field creates a  text input that only accepts numbers.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.
- **Placeholder Text**: The helper text which appears when the input is empty.

#### Template Usage

The API will return an integer, and echo a string.

```HTML+PHP
<p>Age: <?php block_field( 'age' ); ?></p>
```

```HTML+PHP
Again…
<?php
for( $i = 1; $i <= block_value( 'loop' ) $i++ ) {
    echo ' and again…';
}
?>
```

***

### Color
<a name="color" />

The Color field creates a color picker.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.

#### Template Usage

The API will return a string. It could be either a hex value (`#FF00FF`) or an rgba value (`rgba(255, 0, 255, 0.5)`).

```HTML+PHP
<div style="background:<?php block_field( 'background_color' ); ?>"></div>
```

***

### Image
<a name="image" />

The Image field creates a text field expecting an image URL, and includes buttons to Upload an Image or choose on from the Media Library.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Default Value**: The default value for this field when adding the block.

#### Template Usage

The API will return a string containing the image URL.

```HTML+PHP
<img src="<?php block_field( 'feature_image' ); ?>" />
```

***

### Select
<a name="select" />

The Select field creates a dropdown menu input option for the block.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Choices**: The available items in the dropdown menu.
    - Enter each choice on a new line.
    - To specify the value and label separately, use this format: `foo : Foo`.
- **Default Value**: The default value for this field when adding the block.

#### Template Usage

The API will return a string.

```HTML+PHP
<p>Size: <?php block_field( 'tshirt-size' ); ?></p>
```

***

### Multi-Select
<a name="multi-select" />

The Multi-Select field creates a list input option for the block, in which multiple options can be chosen.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Choices**: The available items in the dropdown menu.
    - Enter each choice on a new line.
    - To specify the value and label separately, use this format: `foo : Foo`.
- **Default Value**: The default value for this field when adding the block.
    - Enter each default value on a new line.
    - Use only the value (not the label) of the choice you would like selected.

#### Template Usage

The API will return an array, and echo a comma separated string.

```HTML+PHP
<h2>Featuring:</h2>
<ul>
	<?php foreach ( block_value( 'features' ) as $value ) : ?>
	<li><?php echo $value; ?></li>
	<?php endforeach; ?>
</ul>
```

***

### Toggle
<a name="toggle" />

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
<a name="range" />

The Range field creates a number slider input option for the block, suitable for integers.

#### Settings

- **Help Text**: Instructions to describe the field.
- **Minimum Value**: The minimum value that can be selected within the range.
- **Maximum Value**: The maximum value that can be selected within the range.
- **Step Size**: The smallest change possible while moving the slider.
- **Default Value**: The default value for this field when adding the block.

#### Template Usage

The API will return an integer, and echo a string.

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
<a name="checkbox" />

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
<a name="radio" />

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