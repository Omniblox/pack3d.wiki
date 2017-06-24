# Notes

From ["Show HN: 3D Packing for 3D Printing"](https://news.ycombinator.com/item?id=14614304):

 * ">Note that pack3d runs until stopped, writing its output to disk whenever a new best is found."

 *  "I actually ran it over night to pack a model of a deer, packing 8 of them together."

 * "So it could easily find arrangements that scored around 65% while the best it found was like 52% (lower is better and basically anything under 100% is better than naive packing)."

 * "...in this case we also tend to get stuck in local minima a lot, because they are very deep troughs in the search space. (Annealing does still perform much better than hill climbing though, so it's still worthwhile.) So we can run multiple annealings in parallel and pick the best result."

 * "This is a bit of a naive optimization, though. Thermal properties have to be considered when planning SLS builds. Very dense cross sections will result in long laser scan times, and the quality of those benchies will suffer significantly."

 * Other 2D/3D packing related projects mentioned:

   * <https://github.com/kliment/simarrange> -- "STL 2D plate packer with collision simulation"

   * [SVGnest](http://svgnest.com/) -- "Free and Open Source nesting for CNC machines, lasers and plasma cutters"

From <https://www.michaelfogleman.com/pack3d/>:

 * "Constructing the Bounding Volume Hierarchy for a complex model may take a few seconds (3DBenchy is made up of 225,706 triangles!), but once built we can perform millions of collision checks per second."

 * "Within seconds we can find some nice arrangements..."

 * "The code [...] consists of two binaries: **pack3d** for tightly packing objects via annealing and **binpack** to pack as many objects as possible into a specified volume (e.g. the volume of the printer)."

 * "Note that pack3d runs until stopped, writing its output to disk whenever a new best is found."

 * Note: The annealing tool seems to require manually specifying a specific number of object copies (e.g. `pack3d 2 3DBenchy.stl  # tightly pack 2 boats`) if the goal is replicate one object. To arrange a single set of unique objects it can be called with `pack3d 1 *.stl  # tightly pack various meshes, one of each`.