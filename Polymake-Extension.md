There is also a [Polymake](http://forum.polymake.org/)  extension for the unimodularity test.

Current version is 1.1b: [unimodularity-library-Polymake-1.1b.tar.gz](https://github.com/downloads/xammy/unimodularity-test/unimodularity-library-Polymake-1.1b.tar.gz).

## Usage

Download the tarball, unpack it and open Polymake. Then type:

import_extension ("/unpacked/directory/");

The implemented methods are in application common:

* is_totally_unimodular (A second version of it returns violator indices)
* is_k_modular
* is_strongly_k_modular
* is_unimodular
* is_strongly_unimodular