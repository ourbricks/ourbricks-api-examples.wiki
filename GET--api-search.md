## Description
This method without any parameters will return the featured models from the front page of OurBricks. If the ``q`` parameter is given, it will instead search the database for the given query.

## Resource URL
http://ourbricks.com/api/search

## Parameters
<table>
<tr>
<td valign="top"><b>q</b><br><i>optional</i></td>
<td>A query to search for. Wildcards are allowed. If not specified, the front page, featured items will be returned.<br><br><i>Example: car*</i></td>
</tr>
<tr>
<td valign="top"><b>start</b><br><i>optional</i></td>
<td>An offset to start from. You should use the value of ``next_start`` returned from a query as the start value to continue returning results from where you left off.<br><br><i>Example: 100</i></td>
</tr>
<tr>
<td valign="top"><b>limit</b><br><i>optional</i></td>
<td>The maximum number of results to return. Defaults to 100.<br><br><i>Example: 200</i></td>
</tr>
</table>

## Example Request