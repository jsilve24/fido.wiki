# Rebuilding configure script
If you are having trouble getting OpenMP to work and have found a bug in the configure.ac script 

1. Remember to run `autoreconf` or `autoconf configure.ac` manually after modifying as R just using the resulting `configure` script but will not call autoconf. 
2. Configure also suggesting those changes to RcppArmadillo as really our configure.ac is mostly a shameless copy of theirs. 