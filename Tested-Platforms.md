# Platforms tested

## OK

* Arduino AVR
* Arduino SAMD
* ASF SAMD
* esp-idf ESP32
* ESP8266_RTOS_SDK
* macOS (clang x64)
* debian (gcc x64)

## mostly working

* debian (armv7 x32) - unit test has minor failure

## working in the past, but not tested lately

* VDK blackfin

# C++ level compatibility:

Library favors `c++11` onward. `c++0x` should give you pretty much the same featureset, depending on your gcc version.  `c++98/c++03` is mostly supported, but obviously not everything can easily carry back that far.  Notably `tuples` and observer/subject code isn't supported for `c++03`