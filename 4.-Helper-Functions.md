These functions are for use in your block templates.

### block_field()

```PHP
block_field( $name, $echo = true );
```

Outputs the value of a specific field.

*Note:* If the supplied `$name` doesn't exist, `block_field()` will return `null`.

#### Parameters

- `$name` _(string)_ _(Required)_ The field name
- `$echo` _(bool)_ _(Optional)_ Whether the value should be output or returned.

#### Usage

Output the value of a field as text.

```HTML+PHP
<p><?php block_field( 'testimonial' ); ?></p>
```

Return the value of a field without outputting.

```PHP
$author_name = block_field( 'author', false );
```

Check if the value of the field is set.

```PHP
$url = block_field( 'url', false );

if ( ! empty( $url ) ) {
    echo '<a href="' . $url . '">Click me!</a>';
}
```

***

### block_value()

```PHP
block_value( $name );
```

Helper function for returning the value of a field without any output. Essentially the same as `block_field( $name, false );`.

#### Parameters

- `$name` _(string)_ _(Required)_ The field name

#### Usage

Return the value of a field.

```PHP
$author_name = block_value( 'author' );
```

***

### block_config()

```PHP
block_config();
```

Helper function for returning the block's settings.

#### Usage

Outputs the block's icon.

```PHP
$block = block_config();
$icon  = $block['icon'];
$icons = block_lab_get_icons();

if ( isset( $icons[ $icon ] ) ) {
	echo $icons[ $icon ];
}
```
***

### block_field_config()

```PHP
block_field_config( $name );
```

Helper function for returning the field's settings.

*Note:* If the supplied `$name` doesn't exist, `block_field_config()` will return `null`.

#### Parameters

- `$name` _(string)_ _(Required)_ The field name

#### Usage

List all available options from a Select field.

```PHP
$select = block_field_config( 'select' );
if ( isset( $select['options'] ) ) {
	foreach( $select['options'] as $option ) {
		echo '<li>' . $option['label'] . '</li>';
	}
}
```
