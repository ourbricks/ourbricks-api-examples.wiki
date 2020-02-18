## Description
Once an access token is attained, this URL can be used to upload a model to OurBricks on behalf of the authenticated user.

## Resource URL
http://ourbricks.com/api/upload

## Parameters
<table>
<tr>
<td valign="top"><b>title</b><br><i>optional</i></td>
<td>Title of the model<br><br><i>Example: Car</i></td>
</tr>
<tr>
<td valign="top"><b>description</b><br><i>optional</i></td>
<td>Description of the model<br><br><i>Example: This is a car</i></td>
</tr>
<tr>
<td valign="top"><b>tags</b><br><i>optional</i></td>
<td>A comma-separated list of tags to assign to the model<br><br><i>Example: car, vehicle</i></td>
</tr>
<tr>
<td valign="top"><b>author</b><br><i>optional</i></td>
<td>The author of the model<br><br><i>Example: Joe Smith</i></td>
</tr>
<tr>
<td valign="top"><b>license</b><br><i>optional</i></td>
<td>What license the model is available under. See the list of [[licenses]] for details. This should be the text string, not the code. If not specified, this will default to CC Attribution.<br><br><i>Example: All Rights Reserved</i></td>
</tr>
<tr>
<td valign="top"><b>price</b><br><i>optional</i></td>
<td>If the license given is "For Sale", this should be set to a value in USD to set the price. Otherwise ignored.<br><br><i>Example: 20.49</i></td>
</tr>
</table>
