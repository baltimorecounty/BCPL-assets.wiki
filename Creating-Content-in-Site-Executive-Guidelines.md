This will provide tips and tricks when adding content in a Site Executive page.

## Creating Tables
Creating tables should be just about the same it always was with one additional step. In order to give our users the best experience we will want to ensure these tables are responsive. To do that you will want to wrap all tables in a div with the class `table-responsive` as seen in this example:

```html
<div class="table-responsive">
  <table>
    <tbody>
      <tr>
        <th colspan="1" rowspan="1">Day</th>
        <th colspan="1" rowspan="1">Opens</th>
        <th colspan="1" rowspan="1">Closes</th>
      </tr>
      <tr>
        <td colspan="1" rowspan="1">Sunday</td>
        <td colspan="1" rowspan="1">1 p.m.</td>
        <td colspan="1" rowspan="1">5 p.m.</td>
      </tr>
    </tbody>
  </table>
</div>

```