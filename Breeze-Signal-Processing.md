needs `import breeze.signal._`  
(features are new in v. 0.6)


### Basic Operations


| Operation | Breeze | Matlab |Numpy |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Convolve | `convolve( denseVector )` | `` | ``  |
| Correlate | `correlate( denseVector )`  |  `` |  ``|
~~these Breeze functions will use fft convolution by default for floating point DenseMatrixes and DenseVectors. For Int and Long DV/DMs, you can specify fft convolution by specifying the optional argument `optMethod = OptMethod.FFT`~~

### Transforms

| Operation | Breeze | Matlab | Numpy |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 1D Fourier transform | `fourierTr( denseVector )` | `fft( vector )` | `fft( a )`  |
| 1D Inverse Fourier transform | `iFourierTr( denseVector )`  |  `ifft( vector )` |  `ifft( a )` |
| 2D Fourier Transform | `fourierTr( denseMatrix )`  | `fft2( matrix )` | `fft2( a )` |
| 2D Inverse Fourier Transform | `iFourierTr( denseMatrix )`  | `ifft2( matrix )` |  `ifft2( a )` |


### Filtering
| Operation | Breeze | Matlab | Numpy |
| ---- | ---- | ---- | ---- | ---- | ---- |
| Filter | `filter( denseVector, denseVector )` | `` | ``  |