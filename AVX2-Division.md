# AVX2 Division
The operations for integers in AVX2 only allow additions, subtractions, and multiplications. It does not include division as part of the instructions. However, division is necessarsy for the `AVXRunSumProcessor` to scale down the running sum and the incoming signal.
Consider trying to divide a vector signal `x` by scalar divisor `div` over all elements. In AVX2, we use the following:
```cpp
__m256i divisor = _mm256_set1_epi16(0x7FFF / div);
__m256i result = _mm256_mulhrs_epi16(x, divisor);
```

Pseudocode:

Let `x` be an array of 16 16-b elements with arbitrary values (our signal).
Let `div` be some scalar int16 value.
Let `result` be an array of 16 16-b elements.
```pseudo
for i = [0..7], do
  a <- x[i];
  b <- 0x7FFF / div;
  int32 mulhrs <- int32(a) * int32(b);
  mulhrs <- (mulhrs >> 14) + 1;
  mulhrs <- mulhrs >> 1;
  result[i] <- int16(mulhrs);
done
```
Single element with carried math:
```math
	  \begin{align*}
	  b &\gets \dfrac{(2^{15} - 1)}{div};\\
	  \mathtt{mulhrs} &\gets \mathtt{int32}\left(a\right) \times \mathtt{int32}\left(b\right) = a \times \dfrac{2^{15} - 1}{div};\\
	  \mathtt{mulhrs} &\gets \left(\mathtt{mulhrs} / 2^{14}\right) + 1 = a\dfrac{2^{15} - 1}{div} \times 2^{-14} + 1 = a\dfrac{2 - 2^{-14}}{div} + 1 = a\dfrac{2}{div} + 1;\\
	  \mathtt{mulhrs} &\gets \mathtt{mulhrs} / 2 = \left(a\dfrac{2}{div} + 1\right) / 2 = \dfrac{a}{div} + 0.5;\\
	  \mathtt{mulhrs} &\sim \dfrac{a}{div};
	  \end{align*}
```
The math case is naive in how the values are carried, and the true result of the division does not follow traditional rounding schemes. The rounding points actually depends on the scalar `div`. Typically, `>=0.6` will round up and `<0.6` will round down.