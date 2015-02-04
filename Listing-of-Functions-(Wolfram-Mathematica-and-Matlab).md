# Listing of Functions

## Mathematica

[Coeff[m,b]](wiki/Coeff)

\pmb{ Description: }Extracts the coefficient of the blade b in the multivector m.

\pmb{ Arguments: }b is a blade of grade and m is a multivector.

\subsection*{2.2 Dual[m,d]}

\pmb{ Description: }Calculates the dual of the multivector m in \(R^d\).

\pmb{ Arguments: }m is a multivector and d is a positive integer.

\subsection*{2.3 e[i]}

\pmb{ Description: }e[i] is used to denote the i-th basis vector of \(R^d\).

\pmb{ Arguments: }i is a integer greater than zero.

\subsection*{2.4 GADraw[m,v]}

\pmb{ Description: }Plots a multivector m in \(R^3\). To change the plot's view v, it must be used the ViewPoint function.

\pmb{ Arguments: }m is a multivector and v is the view point of the plot.

\pmb{ Comments: }v can be omitted and the default value is ViewPoint$\to \{$0,1,0$\}$.

\subsection*{2.5 GeometricCos[m,n]}

\pmb{ Description: }Calculates the power series of the function Cos of the multivector m to a power n.

\pmb{ Arguments: }m is a multivector and n a positive integer.

\pmb{ Comments: }n can be omitted and the default value is 10.

\subsection*{2.6 GeometricExp[m,n]}

\pmb{ Description: }Calculates the power series of the function Exp of the multivector m to a power n.

\pmb{ Arguments: }m is a multivector and n a positive integer.

\pmb{ Comments: }n can be omitted and the default value is 10.

\subsection*{2.7 GeometricPower[m,n]}

\pmb{ Description: }Calculates the n-th power of the multivector m.

\pmb{ Arguments: }m is a multivector and n a positive integer.

\subsection*{2.8 GeometricProduct[m1,m2,...]}

\pmb{ Description: }Calculates the geometric product of the multivectors m1,m2,...

\pmb{ Arguments: }m1,m2,... are multivectors.

\subsection*{2.9 GeometricProductSeries[sym,m,n]}

\pmb{ Description: }Calculates the power series of the function sym of the multivector m to a power n.

\pmb{ Arguments: }sym is a \textit{ Mathematica} function, m is a multivector and n a positive integer.

\pmb{ Comments: }sym is any function which can be represented as a power series about zero. n can be omitted and the default value is 10.

\subsection*{2.10 GeometricSin[m,n]}

\pmb{ Description: }Calculates the power series of the function Sin of the multivector m to a power n.

\pmb{ Arguments: }m is a multivector and n a positive integer.

\pmb{ Comments: }n can be omitted and the default value is 10.

\subsection*{2.11 GeometricTan[m,n]}

\pmb{ Description: }Calculates the power series of the function Tan of the multivector m to a power n.

\pmb{ Arguments: }m is a multivector and n a positive integer.

\pmb{ Comments: }n can be omitted and the default value is 10.

\subsection*{2.12 Grade[m,r]}

\pmb{ Description: }Extracts the term of grade r from the multivector m.

\pmb{ Arguments: }m is a multivector and r a positive integer.

\subsection*{2.13 i}

\pmb{ Description: }Denotes the first complex component of a quaternion (see also j and k)

\pmb{ Arguments: }None.

\subsection*{2.14 Im[q]}

\pmb{ Description: }Extracts the complex part of a quaternion q.

\pmb{ Arguments: }q is a quaternion.

\subsection*{2.15 InnerProduct[m1,m2,...]}

\pmb{ Description: }Calculates the inner product of the multivectors m1,m2,...

\pmb{ Arguments: }m1,m2,... are multivectors.

\subsection*{2.16 j}

\pmb{ Description: }Denotes the second complex component of a quaternion (see also i and k)

\pmb{ Arguments: }None.

\subsection*{2.17 k}

\pmb{ Description: }Denotes the third complex component of a quaternion (see also i and j)

\pmb{ Arguments: }None.

\subsection*{2.18 Magnitude[m]}

\pmb{ Description: }Calculates the magnitude of the multivector m.

\pmb{ Arguments: }m is a multivector.

\subsection*{2.19 MutivectorInverse[m]}

\pmb{ Description: }Calculates (if it exists) the inverse of the multivector m.

\pmb{ Arguments: }m is a multivector.

\subsection*{2.20 OuterProduct[m1,m2,...]}

\pmb{ Description: }Calculates the outer product of the multivectors m1,m2,...

\pmb{ Arguments: }m1,m2,... are multivectors.

\subsection*{2.21 Projection[v,b]}

\pmb{ Description: }Projects the vector v onto the space spanned by the blade b.

\pmb{ Arguments: }v is a vector and b a r-blade.

\subsection*{2.22 Pseudoscalar[n]}

\pmb{ Description: }Gives the pseudoscalar (volume element) of \(R^n\).

\pmb{ Arguments: }n is a positive intger.

\subsection*{2.23 QuaternionConjugate[q]}

\pmb{ Description: }Calculates the conjugate of the quaternion q.

\pmb{ Arguments: }q is a quaternion.

\subsection*{2.24 QuaternionInverse[q]}

\pmb{ Description: }Calculates the inverse of the quaternion q.

\pmb{ Arguments: }q is a quaternion.

\subsection*{2.25 QuaternionMagnitude[q]}

\pmb{ Description: }Calculates the magnitude of the quaternion q.

\pmb{ Arguments: }q is a quaternion.

\subsection*{2.26 QuaternionProduct[q1,q2,...]}

\pmb{ Description: }Calculates the product of the quaternions q1,q2,...

\pmb{ Arguments: }q1,q2,... are quaternions.

\subsection*{2.27 Re[q]}

\pmb{ Description: }Extracts the real part of the quaternion q.

\pmb{ Arguments: }q is a quaternion.

\subsection*{2.28 Reflection[v,w,x]}

\pmb{ Description: }Calculates the specular reflection of the vector v by the plane spanned by the vectors w and x.

\pmb{ Arguments: }v, w and x are vectors.

\subsection*{2.29 Rejection[v,b]}

\pmb{ Description: }Calculates the orthogonal projection of the vector v onto the orthogonal complement to the space spanned by the blade b.

\pmb{ Arguments: }v is a vector and b a r-blade.

\subsection*{2.30 Rotation[v,w,x,theta]}

\pmb{ Description: }Rotates the vector v, by an angle theta. The plane spanned by w and x is left invariant.

\pmb{ Arguments: }v, w and x are vectors and theta is the rotation angle in degrees.

\pmb{ Comments: }theta can be omitted and in such case, the rotation angle is that formed by the vectors w and x.

\subsection*{2.31 ToBasis[v]}

\pmb{ Description: }Transforms a vector from the \textit{ Mathematica} notation (list) to a linear combination of vectors e[i].

\pmb{ Arguments: }v is a vector given in standard notation (list).

\subsection*{2.32 ToVector[v,d]}

\pmb{ Description: }Transforms a vector from a linear combination of vectors or multivectors in the canonical form e[i] to the standard notation
in \textit{ Mathematica} (d-dimensional list).

\pmb{ Arguments: }v is a vector and d positive integer.

\pmb{ Comments: }d can be omitted and in such case the list's dimension is the greatest dimension of the basis vectors e[i].

\subsection*{2.33 Turn[m]}

\pmb{ Description: }Gives the reverse of the multivector m.

\pmb{ Arguments: }m is a multivector.