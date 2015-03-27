# Compilation Problems

1. During compilation with boost1.37 and gcc4.3 you get an error in boost\_dynamic\_bitset.
  * This is a bug in boost 1.37.  You can patch line 1024 to `"return do_count(m_bits.begin(), num_blocks(), Block(0) static_cast<value_to_type<true> *>(0))"` in the file /usr/local/include/boost/dynamic\_bitset/dynamic\_bitset.hpp

2. When using boost1.38 and gcc4.4, you get an error like: "error: ‘template<class
>> _Tp> struct std::is\_empty’ is not a function"
  * This is again a bug in boost.  You can patch all instances of is\_empty to boost::filesystem::is\_empty._

# Runtime Problems

3. Using boost version less than 1.37, you receive barrier deadlock errors even with simple kernels.
  * Another bug in boost.  Ocelot requires boost version of at least 1.37.