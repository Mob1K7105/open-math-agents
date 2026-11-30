# Proofs for seven MathOverflow and Math Stack Exchange questions

These write-ups give proofs in ordinary mathematical notation. Each section links to the problem it addresses.

## Triangular powers modulo powers of two

The following theorem answers Part (iii) of Zhi-Wei Sun’s MathOverflow question. [Original question](https://mathoverflow.net/questions/507271/least-m-in-mathbb-z-such-that-akk-1-2-1-le-k-le-n-are-incongruent)

Let $T_i=i(i-1)/2$, and let $s_a(n)$ be the least positive modulus for which $a^{T_1},\ldots,a^{T_n}$ are pairwise distinct. Then
$$
\boxed{s_a(2^{60k+19})=2^{60k+21}
\quad\text{for every }k\ge0\text{ and every }a\equiv\pm3\pmod8.}
$$

### Proof

Fix $r=60k+19$ and put $N=2^r$. We show that $4N$ works and that every smaller modulus gives a collision.

**The modulus $4N$.** Since $a\equiv\pm3\pmod8$, we have $v_2(a^2-1)=3$. Repeated squaring gives $v_2(a^{2^h}-1)=h+2$ for $h\ge1$, because $a^{2^h}+1\equiv2\pmod8$. Thus $a$ has order $N$ modulo $4N$.

For $1\le i<j\le N$,
$$
2(T_j-T_i)=(j-i)(j+i-1).
$$
The factors have opposite parity, and the even factor is positive and less than $2N$. Their product therefore cannot be divisible by $2N$. So $T_j-T_i$ is never divisible by $N$, and the powers are distinct modulo $4N$.

**A collision criterion.** If $x,y$ are positive integers of opposite parity with $2d\mid xy$, then
$$
i=\frac{|x-y|+1}{2},\qquad j=\frac{x+y+1}{2}
$$
satisfy $1\le i<j$ and $d\mid T_j-T_i$. Write $F(d)$ for the longest initial run of triangular numbers distinct modulo $d$. Taking $x=2^{e+1}$ and $y=t$ for $d=2^e t$, with $t$ odd, gives
$$
F(d)\le 2^e+\frac{t-1}{2}.
\tag{1}
$$
If $t\ge3$, this also gives $F(d)\le(d+1)/2$, since $x+y\le xy/2+2$ for $x,y\ge2$.

The five numbers
$$
N+1,\quad 2N+1,\quad 3N+1,\quad 4N-1,\quad 4N-5
\tag{2}
$$
are composite. The first and last are divisible by $3$, the third by $5$, and the fourth by $7$. The second is $X^5+1$ for $X=2^{(r+1)/5}>1$.

In particular, no prime below $4N$ is $1\pmod N$. It follows that whenever $u<4N$ is coprime to $a$, its order $d=\operatorname{ord}_u(a)$ is **not divisible by $N$**. Indeed, the order modulo an odd prime power $q^b\mid u$ divides $q^{b-1}(q-1)$. The order modulo $2^b\mid u$ also has no factor $N$: here $b\le r+1$, and for $b\ge3$ the order divides $2^{b-2}$. The Chinese remainder theorem takes the least common multiple of the local orders, which still cannot contain the power of two $N$.

**Smaller moduli coprime to $a$.** The moduli $1$ and $2$ give collisions immediately. For the others, it suffices to find a collision of triangular numbers modulo the order of $a$, or modulo any multiple of that order.

- If the modulus is an odd prime $p$, use $p-1=2^e t$. For $t=1$ or $3$, (2) forces $e<r$, so (1) gives $F(p-1)\le N/2+1<N$. For $t\ge5$ and $e=1$, (1) gives $F(p-1)\le(p+5)/4<N$, since $p\equiv3\pmod4$ and $4N-1,4N-5$ are composite. For $t\ge5$ and $e\ge2$, we have $2^e(t-4)\ge2t-2$, except when $p=21$. Thus (1) gives $F(p-1)\le(p-1)/4<N$.
- If the modulus is $p^b$ for an odd prime $p$ and $b\ge2$, take $x=2(p-1)$ and $y=p^{b-1}$ in the collision criterion. Their product is $2\varphi(p^b)$, so
  $$
  F(\varphi(p^b))\le p-1+\frac{p^{b-1}-1}{2}\le\frac{p^b}{4}<N.
  $$
  The middle inequality follows from $(p-2)p^{b-1}\ge4p-6$. Its only exception is $p^b=9$, where the same pair gives $F(6)\le3<N$.
- For the remaining composite moduli $m$, the order $d$ is at most $2N-2$. If $m$ is even, this follows from $\varphi(m)\le m/2$ and the evenness of $\varphi(m)$. If $m$ is odd with at least two distinct prime factors, the local totients are even, so their least common multiple is at most $\varphi(m)/2\le(m-2)/2$. When $d$ is a power of two, $N\nmid d$ gives $F(d)\le d<N$. Otherwise (1) gives $F(d)\le(d+1)/2<N$.

**Smaller moduli sharing a factor with $a$.** Write $m=uv$, where $u$ is coprime to $a$ and $v>1$ consists of all the prime-power factors of $m$ whose primes divide $a$. Since $a$ is odd, $v\ge3$, so $u<4N/3$. Put $K=r+3$. For every $i\ge K$, $a^{T_i}\equiv0\pmod v$, since $T_K\ge r+2$ and every prime-power exponent in $v$ is less than $r+2$.

It remains to find a collision modulo $u$ with both indices at least $K$. Let $d=\operatorname{ord}_u(a)$, taking $d=1$ for $u=1$, and write $d=2^e t$ with $t$ odd. Start with $x=2^{e+1}$ and $y=t$. Since $N\nmid d$, $x\le N$. Also $x+y\le 4N/3+2<2N-1$, using $x+y\le d+2$ when $t\ge3$, and $x+y\le N+1$ when $t=1$.

If $|x-y|\ge2K-1$, the collision criterion already gives $K\le i<j\le N$. Otherwise let $z=\min(x,y)$ and $w=\max(x,y)$. Then
$$
z\le\sqrt{2d}<2\sqrt N\le N/8,\qquad K\le N/8,\qquad w\le3N/8.
$$
Replace $z$ by the first odd multiple $z'$ of $z$ with $z'-w\ge2K-1$. This preserves opposite parity and divisibility of the product by $2d$. The spacing between odd multiples is $2z$, so
$$
z'+w<2w+2K+2z\le5N/4<2N-1.
$$
The collision criterion now gives $K\le i<j\le N$. The powers agree modulo $u$ and both vanish modulo $v$, so they agree modulo $m$.

Every modulus below $4N$ gives a collision, while $4N$ separates all $N$ powers. Therefore $s_a(N)=4N$. As $k$ varies, this gives infinitely many distinct powers of two, proving the conjecture.

## When every cross-intersection has exactly one element

Let $\mathcal A,\mathcal B\subseteq 2^X$ be nonempty, with $|A\cap B|=1$ for every $A\in\mathcal A$ and $B\in\mathcal B$. The MathOverflow post asks how to characterize such pairs, especially the maximal ones. [Original question](https://mathoverflow.net/questions/516995/two-sets-with-special-intersection-properties)

**Every maximal pair can be generated from at most $|X|$ seed sets on one side.** Identify sets with their incidence vectors, so intersection size is a dot product. Choose the seed vectors, take $\mathcal B$ to be all Boolean vectors having dot product $1$ with each seed, and then take $\mathcal A$ to be all Boolean vectors having dot product $1$ with every member of $\mathcal B$. Every seed belongs to the resulting $\mathcal A$, so neither family can be enlarged. Conversely, given any nonempty maximal pair, choose an affine basis of $\mathcal A$ as the seeds. It gives the same dot-product constraints as all of $\mathcal A$. There are at most $|X|$ seeds because the affine hull lies in the hyperplane $x\cdot b=1$ for any $b\in\mathcal B$.

There is also a **sharp bound**
$$
|\mathcal A|\,|\mathcal B|\le 2^{|X|-1}.
$$
If the affine hull of $\mathcal A$ has dimension $r$, the constraints on $\mathcal B$ give $r$ independent homogeneous equations from differences of vectors in $\mathcal A$, plus one independent equation with right-hand side $1$. Thus the affine hull of $\mathcal B$ has dimension at most $|X|-r-1$. A $d$-dimensional affine subspace contains at most $2^d$ Boolean vectors, since some $d$ coordinates determine every point in it. Multiplying the two bounds proves the claim. Equality holds when $\mathcal B=\{\{x\}\}$ and $\mathcal A$ consists of all sets containing $x$.

## The least exponent for a product of Mersenne numbers

The original thread contains a hint. The minimality argument below also works in **every integer base $a\ge2$**. [Original question](https://math.stackexchange.com/questions/5152844/conjecture-on-2n-12m-1-mid-2q-1)

For positive $m,n$, the least positive $q$ such that $(a^n-1)(a^m-1)\mid a^q-1$ is
$$
\boxed{\operatorname{lcm}(m,n)\bigl(a^{\gcd(m,n)}-1\bigr)}.
$$

Put $L=\operatorname{lcm}(m,n)$, $A=a^n-1$, $B=a^m-1$, $D=\gcd(A,B)$, and $M=\operatorname{lcm}(A,B)$. Divisibility by $A$ and $B$ separately forces $n\mid q$ and $m\mid q$, by reducing the exponent modulo $n$ and $m$. So write $q=Lt$.

Let $C=a^L-1$. For any prime $p\mid D$, the geometric sums $C/A$ and $C/B$ are congruent modulo $p$ to $L/n$ and $L/m$, respectively. Those two lengths are coprime, so $p$ cannot divide both sums. Since $C/M$ divides both, $\gcd(C/M,D)=1$. Now
$$
a^{Lt}-1=C\bigl(1+a^L+\cdots+a^{L(t-1)}\bigr).
$$
The parenthesized sum is $t$ modulo $D$. Since $AB=MD$, the desired divisibility holds exactly when $D\mid t$. The least $t$ is therefore $D=a^{\gcd(m,n)}-1$, by the Euclidean algorithm.

## A sharper binomial congruence

For an odd prime $p$ and $k\ge2$, the post asks whether $p^k$ divides the sum below. Its **exact** congruence is [Original question](https://math.stackexchange.com/questions/5080994/proving-a-congruence-of-a-sum-of-binomial-coefficients)
$$
\boxed{\sum_{i=1}^{k-1}p^{p^i-1}\binom{p^{k-1}}{p^i}
\equiv p^{k+p-3}\pmod{p^{k+p-2}}.}
$$

With $N=p^{k-1}$, the $i$-th summand is
$$
p^{k+p^i-i-2}\binom{N-1}{p^i-1}.
$$
Modulo $p$, $(1+z)^N=1+z^N$, so the coefficient of $z^j$ in $(1+z)^{N-1}$ is $(-1)^j$ for $0\le j<N$. Taking $j=p^i-1$ shows that the remaining binomial coefficient is $1$ modulo $p$. The exponent of $p$ is strictly smallest at $i=1$, where it equals $k+p-3$. This proves the sharper congruence and, since $p\ge3$, the requested divisibility by $p^k$.

## Counting the roots of an idempotent congruence

Write $n=db$ with $\gcd(d,b)=1$. The number of solutions modulo $n$ to $x^{\varphi(n)}\equiv b^{\varphi(n)}\pmod n$ is
$$
\boxed{\varphi(d)\frac{b}{\operatorname{rad}(b)}}.
$$
This gives the sum formula asked for in the post. [Original question](https://math.stackexchange.com/questions/5059493/number-of-solutions-of-a-congruence-involving-idempotents-in-mathbbz-n-wit)

Modulo each prime power $p^e$ in $n$, units are sent to $1$ by the exponent $\varphi(n)$, and multiples of $p$ are sent to $0$, since $\varphi(n)\ge p^{e-1}(p-1)\ge e$. So the solutions are exactly the $x$ that are units modulo $d$ and multiples of $\operatorname{rad}(b)$ modulo $b$. The Chinese remainder theorem gives the boxed count. Finally, with $h=b/\operatorname{rad}(b)$, multiplicativity of $\varphi$ gives $\sum_{j\mid h}\varphi(jd)=\varphi(d)\sum_{j\mid h}\varphi(j)=\varphi(d)h$.

## Exact greatest common divisors and Bernoulli denominators

The following formulas sharpen Nilotpal Kanti Sinha’s divisibility conjecture. [Original conjecture](https://math.stackexchange.com/questions/5073647/a-conjecture-on-the-divisibility-of-a2nb2n-1a2nb2n-2a2nb)

Let $d_n$ be the reduced denominator of $B_{2n}/(4n)$, and put $s=a^{2n}+b^{2n}$. Taking the gcd over all coprime positive integers $a,b$, we have
$$
\boxed{\gcd_{(a,b)=1}(s-1)(s-2)(s-3)=d_n\qquad(n\ge1).}
$$
For $n\ge2$, the gcd of $(s-1)(s-2)$ alone is already $d_n$. For $n=1$, that two-factor gcd is $12$, while $d_1=24$.

### Proof

Write $k=2n$. The known denominator formula gives $v_2(d_n)=v_2(k)+2$. An odd prime $p$ divides $d_n$ exactly when $p-1\mid k$, and then $v_p(d_n)=v_p(k)+1$. [Bernoulli denominator formula](https://oeis.org/A006863) · [Cameron–Preece, §5.1](https://webspace.maths.qmul.ac.uk/p.j.cameron/csgnotes/lambda.pdf)

**Divisibility.** Suppose $n\ge2$ and $p^e$ is the exact power of $p$ dividing $d_n$. Every integer prime to $p$ has $k$-th power $1$ modulo $p^e$. For odd $p$, this follows from Euler’s theorem, since $p^{e-1}(p-1)\mid k$. For $p=2$, it follows by starting with an odd square modulo $8$ and repeatedly squaring. Every multiple of $p$ has $k$-th power $0$ modulo $p^e$, since $e\le k$ for even $k\ge4$.

At least one of $a,b$ is prime to $p$, so $s\equiv1$ or $2\pmod{p^e}$. Thus $p^e\mid(s-1)(s-2)$. This holds for every prime power in $d_n$.

For $n=1$, the same argument at $p=3$ gives a factor of $3$. If $a,b$ are both odd, then $s\equiv2\pmod8$. If one is even, then $s\equiv1\pmod4$, so $s-1$ supplies a factor of $4$ and $s-3$ supplies a factor of $2$. This proves the required divisibility by $24$. The pair $(a,b)=(2,1)$ gives products $12$ and $24$, proving both gcds are exact at $n=1$.

**Sharpness.** For $n\ge2$, it suffices to use pairs with $b=1$. The three factors then become $a^k,\ a^k-1,\ a^k-2$.

- For an odd prime $p\mid d_n$, take $a=1+p$. Lifting the exponent gives $v_p(a^k-1)=1+v_p(k)$, and the other two factors are prime to $p$.
- For $p=2$, take $a=3$. Then $v_2(3^k-1)=2+v_2(k)$, and the other two factors are odd.
- For $p\nmid d_n$, we have $p\ge5$ and $p-1\nmid k$. The nonzero $k$-th powers modulo $p$ form a subgroup with more than one element. It contains an element outside $\{1,2\}$: the only subgroup of order two is $\{1,-1\}$. Choose $a$ whose $k$-th power is such an element. Then all three factors are prime to $p$.

These choices give exactly the prime exponents in $d_n$, proving both gcd formulas.

## Totally real cubic points on the curve $x^6+4y^3=1$

For every totally real cubic field $K$, the only solutions in $K$ are $(1,0)$ and $(-1,0)$. This answers a question posed by Sergiu Alexandru Bîsceanu. [MathOverflow question](https://mathoverflow.net/questions/518285/totally-real-cubic-points-on-x64y3-1)

### 1. Pass to a genus-two curve

If $a\in K$ and $a^3\in\mathbb Q$, then $a\in\mathbb Q$. Otherwise $a$ has degree three and its minimal polynomial is $T^3-a^3$, which has only one real root. This contradicts total reality.

Suppose there is a solution with $y\ne0$. We also have $x\ne0$, since $x=0$ would give $y^3=1/4$, which is impossible by the preceding observation. Set
$$
t=\frac yx,\qquad w=x^3+2t^3.
$$
Then $P=(t,w)$ lies on the smooth projective genus-two curve $H$ with affine equation
$$
w^2=1+4t^6.
$$
The function $U=w-2t^3$ satisfies $U(P)=x^3$ and $U(w+2t^3)=1$.

If $P$ is rational, then $x^3$ is rational, so $x$ and $y$ are rational. The point $\bigl(-y,(x^3-1)/2\bigr)$ then lies on $E_1\colon v^2+v=a^3$. Its only affine rational points are $(0,0)$ and $(0,-1)$, forcing $y=0$. Thus $P$ has degree three and defines an irreducible rational divisor $D$ of degree three on $H$. [LMFDB entry for $E_1$](https://www.lmfdb.org/EllipticCurve/Q/27/a/4)

### 2. Determine the possible divisor classes

The two maps
$$
(t,w)\longmapsto \bigl(t^2,(w-1)/2\bigr)\in E_1,\qquad
(t,w)\longmapsto \bigl(t^{-2},w/t^3\bigr)\in E_2\colon z^2=b^3+4
$$
pull back invariant differentials to $2t\,dt/w$ and $-dt/w$. These form a basis of regular differentials on $H$, so the induced map $J_H\to E_1\times E_2$ is an isogeny. Both elliptic curves have rank zero, so $J_H(\mathbb Q)$ is finite. [LMFDB entry for $E_1$](https://www.lmfdb.org/EllipticCurve/Q/27/a/4) · [LMFDB entry for $E_2$](https://www.lmfdb.org/EllipticCurve/Q/108/a/2)

At the good primes $5$ and $7$, the same maps give isogenies over the residue fields. Counting directly on the elliptic equations gives point counts $(6,6)$ at $5$ and $(9,3)$ at $7$. Thus the two Jacobian point counts are $36$ and $27$. Prime-to-$p$ torsion injects under reduction at $p$, so $\lvert J_H(\mathbb Q)\rvert$ divides $9$.

Write $P_\pm=(0,\pm1)$, and write $I_\pm$ for the points at infinity where $w/t^3$ tends to $\pm2$. In the local parameter $s=1/t$, put $W=w/t^3$. Since $W^2=4+s^6$, the function $U$ equals $s^3/(W+2)$ at $I_+$ and $s^{-3}(W-2)$ at $I_-$. Consequently,
$$
\operatorname{div}(U)=3(I_+-I_-),
$$
and the leading coefficient of $U$ at $I_+$ is $1/4$.

We can therefore evaluate $U$ on rational divisors modulo rational cubes. At each closed point, take the norm to $\mathbb Q$ of the leading nonzero coefficient of $U$, then multiply these norms with the divisor multiplicities as exponents. Every valuation of $U$ is divisible by three, so changing a local parameter changes the result by a cube. Weil reciprocity makes the evaluation trivial on a principal divisor $\operatorname{div}(f)$. Indeed, in the product of tame symbols, the sign and the factors involving the leading coefficients of $f$ are cubes. Thus the evaluation defines a homomorphism $\chi$ on divisor classes. [Weil reciprocity, Proposition 7.4.4](https://www.math.ens.psl.eu/~benoist/refs/Gille-Szamuely.pdf)

On $J_H(\mathbb Q)$, the image of $\chi$ has order at least three because $\chi([I_+-P_+])=[1/4]$. Its kernel therefore has order at most three. The class $\delta=[P_--P_+]$ belongs to the kernel because $U(P_\pm)=\pm1$. It is nonzero because a function with a single simple pole would give a degree-one map from $H$ to $\mathbb P^1$. The kernel is therefore exactly $\{0,\delta,2\delta\}$.

Since $U(P)=x^3$, the norm of $U(P)$ is a cube. Subtracting the base divisor $3P_+$ now gives the three possibilities
$$
D\sim 3P_+,\qquad D\sim 2P_++P_-,\qquad D\sim P_++2P_-.
$$

### 3. Eliminate the three possibilities

The divisor $P_++P_-$ is canonical up to linear equivalence. The differential $dt/w$ has divisor $I_++I_-$, and the function $t$ gives the equivalence. Riemann–Roch gives $\ell(K_H+P_\pm)=\ell(K_H)=2$, where $K_H$ is a canonical divisor. Thus every effective divisor in $\lvert K_H+P_\pm\rvert$ contains $P_\pm$. This rules out the last two classes for the irreducible cubic divisor $D$.

For the first class, the function
$$
r=\frac{w+1}{2t^3}
$$
has its only pole at $P_+$, of order three. At $P_-$, the numerator vanishes to order six by $(w+1)(w-1)=4t^6$, and $r$ is regular at both infinities. Riemann–Roch gives $\ell(3P_+)=2$, so $1,r$ form a basis. It follows that $D\sim3P_+$ must be a fibre $r=c$ for some $c\in\mathbb Q$.

At $P$ we have $t\ne0$, so $w=2ct^3-1$. Substituting into the equation of $H$ yields
$$
(c^2-1)t^3=c.
$$
This forces $c^2\ne1$ and $t^3\in\mathbb Q$. Total reality then gives $t\in\mathbb Q$, and $w=2ct^3-1$ gives $w\in\mathbb Q$, contradicting the degree of $P$.

All three classes lead to a contradiction. Hence $y=0$ and $x=\pm1$.
