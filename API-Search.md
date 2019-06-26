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
<tr>
<td valign="top"><b>draw_calls_raw</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>draw_calls_with_instance_batching</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>draw_calls_with_material_batching</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>num_effects</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>num_normals</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>num_texcoords</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>num_textures</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>num_triangles</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>num_vertices</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
</tr>
<tr>
<td valign="top"><b>texture_ram</b><br><i>optional</i></td>
<td>See [[Technical Details]] for description.<br><br><i>Example: See [[Range Format]]</i></td>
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
<td>A code that identifies the license assigned for this model. See [[licenses]] for details.</td>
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
<tr>
<td valign="top"><b>technical_details</b></td>
<td>A dictionary of technical details about the model. Technical details are determined asynchronously after a user uploads a model, so shortly after being uploaded, the entries in this dictionary might be null. They could also be null if an error occurred when processing the model. See [[Technical Details]] for details.</td>
</tr>
</table>

## Example Queries
* Featured Models  
http://ourbricks.com/api/search
* Models with _man_ in them that have less than 1500 triangles  
http://ourbricks.com/api/search?q=man&num_triangles=*,1500
* All models with greater than 100 effects  
http://ourbricks.com/api/search?q=*&num_effects=100,*
* All models with between 1000 and 2000 triangles  
http://ourbricks.com/api/search?q=*&num_triangles=1000,2000
* All models with at least 1 texture and texture ram is less than 1MB:  
http://ourbricks.com/api/search?q=*&num_textures=1,*&texture_ram=*,1048576

## Example Request/Response
### Request
```
GET /api/search?q=hill HTTP/1.1
Host: ourbricks.com
```

### Response
```
HTTP/1.1 200 OK
Date: Fri, 21 Oct 2011 16:36:26 GMT
Server: Apache/2.2.14 (Ubuntu)
Content-Length: 2758
Access-Control-Allow-Origin: http://vu.ourbricks.com
Content-Type: application/json

{
    "prev_start": null, 
    "items": [
        {
            "username": "henrik", 
            "description": "Yellow Crane Tower (Chinese: \u9ec4\u9e64\u697c; pinyin: Hu\u00e1ng H\u00e8 L\u00f3u) is a famous and historic tower, first built in the year 223 AD, the current structure however, was rebuilt in 1981. The tower stands on Sheshan (Snake Hill), at the bank of Yangtze River in the Wuchang District, of the city of Wuhan, in Hubei province of central China.", 
            "price": null, 
            "thumbnail_link": "http://vu.ourbricks.com/05e16f4a4f5d9d024c0b2043e7fec72e/processed/ourbricksThumb.jpg?131921388595", 
            "viewer_link": "http://ourbricks.com/viewer/05e16f4a4f5d9d024c0b2043e7fec72e", 
            "id": "05e16f4a4f5d9d024c0b2043e7fec72e", 
            "license_code": "ccby", 
            "technical_details": {
                "num_normals": 149562, 
                "num_triangles": 49862, 
                "num_effects": 39, 
                "num_texcoords": 149574, 
                "texture_ram": 25944064, 
                "draw_calls_raw": 2193, 
                "num_textures": 35, 
                "draw_calls_with_material_batching": 39, 
                "num_vertices": 150964, 
                "draw_calls_with_instance_batching": 219
            }, 
            "title": " Yellow Crane Tower", 
            "author": "\u0410\u043b\u0435\u043a\u0441\u0430\u043d\u0434\u0440 \u0427\u0438\u0433\u0438\u0440\u0438\u043d\u0441\u043a\u0438\u0439", 
            "download_link": "http://vu.ourbricks.com/05e16f4a4f5d9d024c0b2043e7fec72e/processed/ourbricks.zip"
        }, 
        {
            "username": "trevorfsmith", 
            "description": "A modern chair", 
            "price": null, 
            "thumbnail_link": "http://vu.ourbricks.com/d513033b120386b7c61e01e08be6b308/processed/ourbricksThumb.jpg?131921388595", 
            "viewer_link": "http://ourbricks.com/viewer/d513033b120386b7c61e01e08be6b308", 
            "id": "d513033b120386b7c61e01e08be6b308", 
            "license_code": "ccby", 
            "technical_details": {
                "num_normals": 0, 
                "num_triangles": 1096, 
                "num_effects": 2, 
                "num_texcoords": 0, 
                "texture_ram": 0, 
                "draw_calls_raw": 1, 
                "num_textures": 0, 
                "draw_calls_with_material_batching": 1, 
                "num_vertices": 3288, 
                "draw_calls_with_instance_batching": 1
            }, 
            "title": "Hill House Chair", 
            "author": "Alamgis Nasir", 
            "download_link": "http://vu.ourbricks.com/d513033b120386b7c61e01e08be6b308/processed/ourbricks.zip"
        }
    ], 
    "next_start": null
}
```