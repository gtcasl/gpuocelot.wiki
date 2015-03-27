# Introduction

This page describes the general procedure for adding code that you developed to Ocelot.

# Hard Requirements

  1. Submit a High Level Design document describing your addition to the [Ocelot mailing list](http://groups.google.com/group/gpuocelot?pli=1).
  1. Pass a code review by at least one Ocelot contributor

# Slightly Less Hard Requirements

  1. Be fully ANSI C++ compliant, generate no warnings on GCC 4.x
  1. Adhere to a single code style.  Your pick, but it needs to be consistent.  We recommend one of these [llvm](http://llvm.org/docs/CodingStandards.html), [google](http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml), or [boost](https://svn.boost.org/trac/boost/wiki/Guidelines/Requirements#Design_and_Programming)