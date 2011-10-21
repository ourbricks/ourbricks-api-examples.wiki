## Technical Details
| **Name**          | **Description**
|-------------------|----------------
| draw_calls_raw | When displaying the model in a real-time renderer, this is the number of draw calls required if no batching is done.
| draw_calls_with_instance_batching | When displaying the model in a real-time renderer, this is the number of draw calls required if multiple instances of the same geometry is batched.
| draw_calls_with_material_batching | When displaying the model in a real-time renderer, this is the number of draw calls required if all instances using the same material are batched.
| num_effects | The number of effects (aka materials) contained in the model.
| num_normals | The number of normals used in the model.
| num_texcoords | The number of texture coordinates used in the model.
| num_textures | The number of textures referenced in the model.
| num_triangles | The number of triangles required to display the model. If the model contains polygons, this is the number of triangles after it has been triangulated.
| num_vertices | The number of vertices in the model.
| texture_ram | The amount of texture RAM required to render the model.
