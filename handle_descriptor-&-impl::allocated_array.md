# handle_descriptor

This class is a set of specializaions to minimize memory usage for handle interactions.  There are 3 things handle_descriptor tracks:

* The underlying allocator
* The handle itself
* The size of memory allocated to the handle

Due to the varying nature of allocators, the nature of how to get at this data varies a lot.  We break it down as follows:

* `is_stateful` = is the underlying allocator something that is instantiated, or is it a global
* `is_singular` = is the underlying allocator a one-shot fixed (such as a static stack allocation) or dynamic
  (regular malloc behavior).
* `has_size` = does allocator manage a queryable size metadata with the handle/pointer (true) or do we need to
  track it ourself

Singular allocators have a distinguishing characteristic where no specific pointer or handle is required, since it represents a pre-allocation of one and only one buffer.  So we ephemerally use a bool for the handle, but really the handle is specialized & optimized out.  Recall our allocators deviate from spec in that we `lock` a handle to get at its underlying buffer.

## Allocator Profiles

| name | is_stateful | is_singular | has_size | description |
| ---- | ----------- | ----------- | -------- | ----------- |
| fixed_singlebuf_allocator | yes | yes | yes | compile-time constant sized buffer.  Either a pointer or inline array
| single_fixedbuf_runtimesize_allocator | yes | yes | yes | runtime constant sized buffer.  Expected to be a pointer

NOTE: It is expected the above will be renamed to `layer1::single_allocator`, `layer2::single_allocator`, etc. to simplify naming


# impl::allocated_array

Building on `handle_descriptor`, `impl::allocated_array` also tracks how much of the `handle_descriptor` we are actually using.  

So, in std-library terms, think of `handle_descriptor::size()` as `std::vector::capacity()`, while `impl::allocated_array`'s size as `std::vector::size()`.

Note that `impl::allocated_array` feeds `estd::basic_string` and therefore supports null-terminated sizing.  This is a large part of why it is specialized, so as to not track an underlying `int size` during null-terminated scenarios