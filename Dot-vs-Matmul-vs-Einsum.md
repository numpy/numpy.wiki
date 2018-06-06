Now that `matmul` is a ufunc, we can compare speed of `np.dot`, `np.matmul`, and `np.einsum`. Of course if the 2d arrays' are large, there should be no difference, it all depends on the blas library actually doing the heavy lifting. But what if you call those functions on many 3x3 arrays, and do not use cython to speed things up?

Dot## 

