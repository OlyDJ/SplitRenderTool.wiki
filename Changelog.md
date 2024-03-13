SRT CHANGELOG


v1.0:

- Initial release


v1.1:

- Added new feature: Object Border. Crop render based on selected objects. You just need to select the object/objects you want to render, then press Bake button and render. Support for ALL MODIFIERS including, of course, Geometry Nodes.
   (NOTE: Bake has no preview if any object has a modifier. Bake time depends on final geometry. Geometry Nodes bake time is longer than any other modifier)
- Fixed bug: Animated Border. If "Crop to render region" option is enabled, final image position is wrong. 
- Fixed bug: Animated Border. Removed fade while crop region is near final image borders.

V1.2:

- Added option to Add-ons Preferences to disable Info panel.
- Create Final Composition (Animated and Object Border) now creates a Group node, instead of having all nodes in the editor (so you can import the group into your own composition project).
- Create Final Composition now creates keyframes to disable image before and after Start and End keyframes.
- Fixed bug: Z Buffer error.
- Fixed bug: Animated Border. If image contains alpha, the crop node affects that alpha too.
- Fixed bug: Object Border. If image contains alpha, the crop node affects that alpha too.
- Fixed bug: Object Border. Frames Start and Offset are wrong in the final composition.
- Fixed bug: output names in Object Border.
