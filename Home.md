# Introduction

The Clifford algebra of the vector space ![fig1](wiki/Intro_images/UserGuide_1.png) \(R^{p,q}\), with a bilinear form \(\langle x,y\rangle\) of signature $\mathit{p}$, and an orthonormal basis
\(\left\{e_1,e_2,\text{...},e_n\right\}\), \(i=1,2,\text{...},n (=p+q)\), is generated { }by \(R^{p,q}\) with the relation

\(e_ie_j+e_je_i=2\left\langle e_i,e_j\right\rangle\)

where

\(\left\langle e_i,e_j\right\rangle =0\text{   }\text{if}\text{   }i=j\\
\\
\left\langle e_i,e_i\right\rangle =1\text{   }\text{if}\text{   }i=1,\text{...},p\\
\\
\left\langle e_i,e_i\right\rangle =-1\text{   }\text{if}\text{   }i=p+1,\text{...},n\)

Clifford.m is a package for doing general calculations with Clifford Algebra of \(R^{p,q}\), using \textit{ Mathematica} 5.0 or higher. All results
are given in terms of the orthonormal basis vectors \(\left\{e_1,e_2,\text{...},e_n\right\}\).\\
In session with Clifford.m, basis vectors \(e_i\) are denoted by e[i]. For instance, the multivectors

\(\begin{array}{c}
 A=a e_1+b e_2 \\
 B=1+a\times b+(5-a)e_1e_2 \\
 T=17e_1+a^2e_1e_2e_3, \\
\end{array}\)

must be written as

\begin{doublespace}
\noindent\(\pmb{<<\text{{``}clifford.m{''}}}\)
\end{doublespace}

\begin{doublespace}
\noindent\(\pmb{A=a*e[1]+b*e[2];}\\
\pmb{B=1+a*b+(5-a)*e[1]*e[2];}\\
\pmb{T=17*e[1]+a^2*e[1]*e[2]*e[3];}\)
\end{doublespace}

Care must be taken in perserving the canonical order of the expression since we are using the commutative product * of \textit{ Mathematica} and
expresion are automatically rewritten in canocinal order. The use of the function GeometricProduct is recommended in order to avoid mistakes, thus
for example the multivector \(B=e_1e_3e_2\) must be written as

\begin{doublespace}
\noindent\(\pmb{B=\text{GeometricProduct}[e[1],e[3],e[2]]}\)
\end{doublespace}

\begin{doublespace}
\noindent\(-e_1 e_2 e_3\)
\end{doublespace}

But as a short cut we can type directly

\begin{doublespace}
\noindent\(\pmb{B=-e[1]e[2]e[3]}\)
\end{doublespace}

\begin{doublespace}
\noindent\(-e_1 e_2 e_3\)
\end{doublespace}

The signature of the bilinear form \(\langle x,y\rangle\) can be set by using $\$$SetSignature=p. If no value is specified at the beginning of the
session, the default is \(p=20.\)\\
Whit the exception of the function Dual, it is not necessary to define the dimension of the vector space \(R^{p,q}\). Given two or more multivectors,
the maximun dimension of the space where they are embedded is calculated automatically.

# Listing of Functions (Wolfram Mathematica and Matlab)