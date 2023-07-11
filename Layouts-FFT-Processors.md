# Layouts

## FFT processor layouts (cplx and reim)

FFT and iFFT algorithms is carried-out in place on one of the FFT processors layouts: cplx or reim. The iFFT algorithm is non normalized, so if we run FFT then iFFT, one obtains \(m\) times the original vector. The `cplx` layout and the `reim` layout are both used to represent vectors of complex numbers; in the first one, each complex element is a continuous float64[2], whereas in the second one, we have one vector of with all the real parts followed by one vector with all the imaginary parts.

Given a complex polynomial \[ P(X)=c_0+c_1.X+...+c_{m-1}X^{m-1} \mod X^m-i \]

The complex coefficients of P are always presented in natural order \[
[c_0, \dots, c_{m-1}] \]

The fft vector of \(m\) evaluations of P, that starts from the base root \( \omega \), the evaluations are presented in fracrevbit order:
\[
[P(\omega), P(\omega+\exp(2i\pi.\textrm{frb}_{1}), \dots, P(\omega+\exp(2i\pi.\textrm{frb}_{m-1}) ]
\]
where \( (\textrm{frb}_k)_{k\in\mathbb{N}} \) is the fracrevbit sequence \((0,1/2,1/4,3/4,\dots)\).

By extension, if P is a real polynomial modulo \( X^N+1 \) where \(N=2m\): \[
P(X)=a_0+a_1.X+...+a_{N-1}X^{N-1} \mod X^N+1
\]
P is identified to the complex polynomial of half degree by setting \( c_k = a_k + i. a_{k+m} \). After an FFT, both the real and the complex variant of the polynomial are evaluated on the same list of roots of unity.

### cplx layout (adjacent layout)

The cplx layout is the classical representation for vector of complex numbers: one complex element is  represented by the `cplx = float64[2]` pair `(real,imag)`. A vector of `m` complex elements has layout cplx[m].

For a complex polynomial, the float64 coefficients are presented in order:
\[ [Re(c_0), Im(c_0), \dots, Re(c_{m-1}),Im(c_{m-1})] \].

For a real polynomial, the float64 coefficients are presented in order:
\[ [a_0, a_m, a_1, a_{m+1},\dots, a_{m-1},a_{2m-1}] \].

Evaluations are in fracrevbits order described above, each complex evaluation comes as a (real,imag) pair.

### reim layout (split layout)

In the reim layout, a vector of \(m\) complex numbers is split into two different float64 vectors of \(m\) elements, one for all the real parts, and then one for all the imaginary parts.

When the reim layout is used to represent the coefficients of P, they are given in order \[ [Re(c_0), \dots, Re(c_{m-1}),Im(c_0), \dots, Im(c_{m-1})]. \]

When the reim layout is used to represent the coefficients of a real polynomial P, they are given in the "friendly" order \[ [a_0, \dots, a_{N-1}]. \]

As usual, FFT Evaluations are presented in the same fracrevbits order described above, the m real parts first, followed by the m imaginary parts.

## Coefficient space layouts

In addition to the two FFT processors layouts, the library supports a few coefficients space layouts, that are convertible to and from cplx/reim.