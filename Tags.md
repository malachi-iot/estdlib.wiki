allocators and string policies use `tags` to advertise their feature capabilities.  These amount to something like a `typedef void is_feature_present_tag;` on the participating class.

in a c++11 world, we'd likely use `static constexpr bool is_feature_enabled()`.  However, `tags` have a number of advantages:

* they seem easier to SFINAE around, letting non-participants merely default to omitting any kind of tag declaration
* they are < c++11 compliant

in theory, they are bulkier.  However, getting `is_feature_enabled()` appears to bulk up the code similarly.  Also, tags take up no code space, though this should be a moot point because neither should const/constexpr statics