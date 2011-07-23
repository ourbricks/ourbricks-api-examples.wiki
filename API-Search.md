## Description
This method without any parameters will return the featured models from the front page of OurBricks. If the ``q`` parameter is given, it will instead search the database for the given query. This resource accepts only ``GET`` requests.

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
<td>An offset to start from. You should use the value of <i>next_start</i> returned from a query as the start value to continue returning results from where you left off.<br><br><i>Example: 100</i></td>
</tr>
<tr>
<td valign="top"><b>limit</b><br><i>optional</i></td>
<td>The maximum number of results to return. Defaults to 100.<br><br><i>Example: 200</i></td>
</tr>
</table>

## Response Fields
<table>
<tr>
<td valign="top"><b>items</b></td>
<td>An array of objects containing the result set. See below for more details.</td>
</tr>
<tr>
<td valign="top"><b>next_start</b></td>
<td>If there are more results available, this will be set to an offset that you can use to continue the search. If there are no more values available, this will be set to <i>null</i>.</td>
</tr>
<tr>
<td valign="top"><b>prev_start</b></td>
<td>If the offset given is not at the beginning of the search results, this will be set to the offset to use if you want to retrieve the previous block of results. <i>null</i> if at the beginning of a search.</td>
</tr>
</table>

## Item Fields
<table>
<tr>
<td valign="top"><b>id</b></td>
<td>The unique identifier for the model.</td>
</tr>
<tr>
<td valign="top"><b>title</b></td>
<td>The title of the model.</td>
</tr>
<tr>
<td valign="top"><b>description</b></td>
<td>The description of the model.</td>
</tr>
<tr>
<td valign="top"><b>license_code</b></td>
<td>A code that identifies the license assigned for this model. See the table below for details.</td>
</tr>
<tr>
<td valign="top"><b>download_link</b></td>
<td>A URL where the zip file of the model can be downloaded if the license allows. Otherwise will be set to <i>null</i>.</td>
</tr>
<tr>
<td valign="top"><b>author</b></td>
<td>The original author of the model.</td>
</tr>
<tr>
<td valign="top"><b>price</b></td>
<td>If the model is for sale, this will be the price, in USD. If not for sale, this will be <i>null</i>.</td>
</tr>
<tr>
<td valign="top"><b>thumbnail_link</b></td>
<td>A URL where a thumbnail screenshot of the model can be downloaded.</td>
</tr>
<tr>
<td valign="top"><b>username</b></td>
<td>The username of the user who uploaded the model. If this was an anonymous upload, it will be set to <i>""</i>.</td>
</tr>
<tr>
<td valign="top"><b>viewer_link</b></td>
<td>A URL where the model can be viewed on the OurBricks site.</td>
</tr>
</table>

## Licenses
| **Code**          | **Description**
|-------------------|----------------
| ccby              | CC Attribution
| ccbync            | CC Attribution-NonCommercial
| ccbyncnd          | CC Attribution-NonCommercial-NoDerivs
| cc0               | CC0 (Public Domain)
| allrightsreserved | All Rights Reserved
| forsale           | For Sale

## Example Request/Response
### Request
`http://ourbricks.com/api/search?q=truck`
### Response
    {
        "prev_start": null, 
        "items": [
            {
                "price": null, 
                "thumbnail_link": "http://vu.ourbricks.com/cbe743f813fd8e38a92e8770366495e1/processed/ourbricksThumb.jpg", 
                "username": "henrik", 
                "description": "", 
                "download_link": "http://vu.ourbricks.com/cbe743f813fd8e38a92e8770366495e1/processed/ourbricks.zip", 
                "title": "Fire Truck", 
                "viewer_link": "http://ourbricks.com/viewer/cbe743f813fd8e38a92e8770366495e1", 
                "author": "", 
                "license_code": "ccbyncsa", 
                "id": "cbe743f813fd8e38a92e8770366495e1"
            }, 
            {
                "price": null, 
                "thumbnail_link": "http://vu.ourbricks.com/c699f59c9c61bd9d70ce7b4f7ec50c53/processed/ourbricksThumb.jpg", 
                "username": "edmundzhu", 
                "description": "Delta3d Asset", 
                "download_link": "http://vu.ourbricks.com/c699f59c9c61bd9d70ce7b4f7ec50c53/processed/ourbricks.zip", 
                "title": "M939 Truck", 
                "viewer_link": "http://ourbricks.com/viewer/c699f59c9c61bd9d70ce7b4f7ec50c53", 
                "author": "", 
                "license_code": "ccby", 
                "id": "c699f59c9c61bd9d70ce7b4f7ec50c53"
            }, 
            {
                "price": null, 
                "thumbnail_link": "http://vu.ourbricks.com/562876f9241f30baf21d77060ba60726/processed/ourbricksThumb.jpg", 
                "username": "", 
                "description": "\"Pickup\" was rebuilt by M. S. Dunhour at Delta3d and may be freely used and distributed.   \n", 
                "download_link": "http://vu.ourbricks.com/562876f9241f30baf21d77060ba60726/processed/ourbricks.zip", 
                "title": "Pickup Truck", 
                "viewer_link": "http://ourbricks.com/viewer/562876f9241f30baf21d77060ba60726", 
                "author": "Delta3d Exporting", 
                "license_code": "ccby", 
                "id": "562876f9241f30baf21d77060ba60726"
            }
        ], 
        "next_start": null
    }