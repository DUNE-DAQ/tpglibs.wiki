# AVX2 Frame Expansion
To be true to the hardware operations that happen, this will use descending index notation.

## Expected Data Frames
The expected data frames will have 64 time slices of 64 channels. Each sample in this is at 14 bits. However, AVX2 will read 256 bits at a time and allows operations for 32 lanes of 8 b, 16 lanes of 16 b, 8 lanes of 32 b, 4 lanes of 64 b, 2 lanes of 128 b, and the full register of 256 b. Thus the packed 14 b samples will be problematic and need to be expanded into 16 b. TPG will then make use of the 16 lanes of 16 b format.

The expansion in AVX2 can then only make use of 256 b at a time, or a sub-frame of the full data frame. Initially, this register will hold the samples from 18 channels and 4 bits from the next channel. Since the target is to expand from 14 b samples to 16 b and make use of 16 lanes, the samples from the last 2 channels and remaining 4 bits are ignored for an immediate sub-frame. They will, however, still be read, but the applied sequence of operations ignores their contents and eventually fills with 0s. The frame expansion is actually done as sub-frame expansion and processed immediately, but to store the expanded sub-frame and create an expanded full frame would be trivial.

## Pseudocode
Let `subframe` be the 256 b register with the 16 complete 14 b samples and 32 b of random values.
```pseudo
even <- subframe;
odd <- subframe;
for (i, j) in enumerate({1, 0, 1, 2, 3, 4, 5, 6}), do
  (k, l) <- (32*i, 32*j);
  odd[k + 31 : k] <- subframe[l + 31 : l];
done

for (i , shift) in enumerate({30, 22, 14, 6}), do
  k <- 64 * i;
  odd[k + 63 : k] <- odd[k + 63 : k] >> shift;
done

for (j, shift) in enumerate({6, 14, 22, 30}), do
  l <- 64 * j;
  even[l + 63 : l] <- even[l + 63 : l] << shift;
done

both <- 256 b register of 0s;
for (i, b) in enumerate({0, 1, 0, 1, 0, 1, 0, 1}), do
  k <- 32 * i;
  if b == 1, then
    both[k + 31 : k] <- odd[k + 31 : k];
  else
    both[k + 31 : k] <- even[k + 31 : k];
  end
done
```
The shift operations results in two halves, odd rows and even rows (1-index), that have 2 14 b samples which are center aligned on a 32 b lane. The 2 most-significant bits and 2 least-significant bits for these center-aligned lanes are from the preceding and proceeding 14 b samples.

Let `left` and `right` be 256 b registers of zeros.
```pseudo
for i in [0..7], do
  k <- 32 * i;
  left[k + 31 : k] <- both[k + 31 : k] & (0x3FFF << 16);
  right[k + 31 : k] <- (both[k + 31 : k] & 0xFFFF) >> 2;
done

expanded_subframe <- left | right;
```

## Expansion Diagram
The following image has the AVX2 operations and arguments applied to the registers for visualization. In AVX2, the sequence of operations truly makes use of the 32 b lane, 64 b lane, and full 256 b register operations with the target of 16 b lanes. The diagram uses the 32 b lane representation as this appears the most visually pleasing for the intended output.

White, hyphenated cells are known 0 bit cells. The exception to this is the first case for the last 2 rows; these cells are truly the 32 bits of the following register, but are quickly filled with 0s.

Horizontally adjacent cells in the same color category represent a 14 b sample. These are the targets to expand into 16 b with 2 additional 0s in the most significant bits.

![avx2-frame-expansion](https://github.com/user-attachments/assets/e92f8051-9834-40b4-b24f-8deb2eb86349)