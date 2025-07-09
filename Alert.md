# Alert

## Example
```blade
<x-bootstrap::alert variant="success">
    <!-- Alert content -->
</x-bootstrap::alert>
```

## Variants
The `<x-bootstrap::alert>` component supports the following variants:

* `primary`
* `secondary`
* `success`
* `danger`
* `warning`
* `info`
* `light`
* `dark`

## Dismissible alerts
An alert can also optionally be “dismissible”. This will add a [close button](https://github.com/martinbean/laravel-bootstrap/wiki/close-button) to the alert that will dismiss the alert when pressed.

```blade
<x-bootstrap::alert dismissible variant="danger">
    <!-- Alert content -->
</x-bootstrap::alert>
```