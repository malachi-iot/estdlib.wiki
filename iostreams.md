# Streambufs

Generally speaking these eschew virtual functions and furthermore deviate from stock `std` streambufs in the following ways:

* direct buffer access is public, so `eback`, `pbase`, `gptr` etc are fully accessible
* `overflow` and `underflow` also public accessible, to facilitate easier non blocking behavior
   * remember `underflow` grabs any next buffer sequence if need be but does not advance character forward like `uflow` does
* `peek` and friends operate slightly differently to be more non-blocking friendly (more on this later)
* input and output streambufs are fully decoupled so you only incur overhead for the variety you use
* `TBase` style hierarchy so that you may combine input and output together to form a more traditional streambuf if desired
* `in_avail` operates in the dumb way described in `std`.  -1 for definitely no characters available, 0 for maybe/maybe not, > 0 if definitely that # is available

## Streambuf impl

To compensate for lack of virtual functions, streambufs use an *impl* paradigm.  More on this later

## Provided streambufs

### out_span_streambuf

### in_span_streambuf

### out_stringbuf

### in_stringbuf

# IOS

ostream and istream accept a directly embedded templatized streambuf rather than a pointer (though
being template driven, a reference is viable also)

## ostream

operator `<<` has some implementation.  More on this later

## istream

operator `>>` is very unimplemented.  PR anyone?