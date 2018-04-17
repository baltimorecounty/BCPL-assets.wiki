The Tablenator tool will reformat a table to make it render in a vertical, mobile-friendly manner.

## Instructions

1. Add the following snippet to a page, below your table:

```HTML
<script>
bcpl.tablenator.init('.my-table', 768);
</script>
```

## Settings

* The first argument is the jQuery-style selector for the table you're reformatting.
* The second argument is the breakpoint for when you want the table to reformat.

## Gotchas

This script assumes you have the `<th>` and `<td>` rows inside a `<tbody>` element. Yes, it's not semantically correct, but that's how Polaris does it, and if this doesn't work in SE, it'll need to be compensated for as an enhancement.
