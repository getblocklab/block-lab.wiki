These functions are for use in your block templates.

### block_field()

```PHP
block_field( $name, $echo = true );
```

Outputs the value of a specific field.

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
