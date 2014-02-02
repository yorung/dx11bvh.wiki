https://developers.google.com/chart/infographics/docs/formulas

![pic](https://chart.googleapis.com/chart?cht=tx&chl=x%20=%20%5Cfrac%7B-b%20%5Cpm%20%5Csqrt%20%7Bb%5E2-4ac%7D%7D%7B2a%7D)

[7bcdba0ded3198a710d9]

https://gist.github.com/yorung/7bcdba0ded3198a710d9
<script src="https://gist.github.com/yorung/7bcdba0ded3198a710d9.js"></script>

>
inline Matrix q2m(const Quat& q)
{
#define D(a,b) (1 - 2 * (q.v.a * q.v.a + q.v.b * q.v.b)) // diagonal
#define P(a,b,c) (2 * (q.v.a * q.v.b + q.v.c * q.w)) // positive
#define N(a,b,c) (2 * (q.v.a * q.v.b - q.v.c * q.w)) // negative
	return Matrix(D(y,z), P(x,y,z), N(x,z,y), 0,
		   N(x,y,z), D(x,z), P(y,z,x), 0,
		   P(x,z,y), N(y,z,x), D(x,y), 0, 0,0,0,1);
#undef D
#undef P
#undef N
}
`