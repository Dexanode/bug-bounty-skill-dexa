# FHE/Crypto Challenge Environment Setup

Quick-start for building and analyzing C++ FHE libraries (specifically `pvac_hfhe_cpp` by Octra Labs).

## Prerequisites

```bash
# g++ 13+ with AES-NI support
g++ --version  # needs 13+
lscpu | grep aes  # must show 'aes' in flags

# cmake (optional, the library uses Makefile)
apt-get install -y cmake
```

## Build

```bash
git clone --depth 1 https://github.com/octra-labs/pvac_hfhe_cpp.git
cd pvac_hfhe_cpp

# Header-only library — compile tests with:
g++ -std=c++17 -O2 -march=native -I./include -pthread \
  -o build/test_name tests/test_name.cpp

# For the challenge-specific serialization (PVAC v2 format):
# Include the artifact serialize header from the challenge repo
g++ -std=c++17 -O2 -march=native \
  -I./pvac_hfhe_cpp/include \
  -I./hfhe-challenge/source \
  -pthread -o attack attack.cpp
```

## Key Attack Tests

| Test | Purpose | Result |
|------|---------|--------|
| `bounty_r2_attack.cpp` | R² leak from opposite-sign edge pairs | PASS |
| `test_simd_attack.cpp` | 25 SIMD attack vectors | ALL PASS |
| `test_noise_struct.cpp` | Noise structure analysis | PASS |
| `test_struct_v2.cpp` | Structural analysis v2 | TIMEOUT (heavy) |

## Ciphertext Structure (PVAC v2)

```
Header: "PVAC" (4B) + version (1B) + tag (1B) = 6B
u64: slots
u64: n_layers
For each layer:
  u8: rule (0=BASE, 1=PROD)
  if BASE: ztag(u64) + nonce_lo(u64) + nonce_hi(u64) + R_com(32B)
  if PROD: pa(u32) + pb(u32) + R_com(32B)
  u64: nPC, then nPC × 32B Ristretto points
u64: n_c0
n_c0 × 16B Fp values
u64: n_edges
For each edge:
  layer_id(u32) + idx(u16) + ch(u8) + n_weights(u64)
  n_weights × 16B Fp weights
  bitvec: nbits(u64) + nwords(u64) + nwords × 8B
```

## OCTRA Bundle Format

```
Magic: "OCTRA-HFHE-SEED1" (16B)
u64: count
For each: u64(size) + size bytes of PVAC ciphertext
```

## HFHE Parameters (from params.json)

- Field: GF(2^127 - 1) (Mersenne prime)
- H matrix: 8192 × 16384
- Group order B: 337
- LPN: n=4096, t=16384, τ=1/8 (12.5% noise)
- Decryption: `plaintext = c0 + Σ(sgn * w * g^idx * R_inv)`

## Key Observations

1. **`enc_text(pk, sk, ...)` takes SK** — unusual; sk used for noise PRF
2. **`sk.prf_k` is only 256 bits** (4×64-bit) — the LPN secret is 4096 bits
3. **CSPRNG**: `getrandom()` syscall on Linux — cryptographically secure
4. **25/25 attack vectors defended** — developers ran full test suite before challenge
5. **No R² leaks, no ratio clustering, no cross-cipher correlation**
6. **Public key compression**: 0xEC tag, adaptive range coder, near-perfect entropy (8.00 bits/byte)
