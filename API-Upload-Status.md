## Description
This method will return information about an upload. Requires a request token.

## Resource URL
http://ourbricks.com/api/upload-status

## Parameters
<table>
<tr>
<td valign="top"><b>uploadid</b><br><i>required</i></td>
<td>The upload ID of the model to get status information for.<br><br><i>Example: d04f811d6631f8cc042bea9c97a8aa00</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
<td valign="top"><b>complete</b></td>
<td>A boolean indicating whether the upload has finished processing.</td>
</tr>
<tr>
<td valign="top"><b>status_message</b></td>
<td>If specified, contains a human-friendly message indicating what stage of processing the model is in.</td>
</tr>
</table>
