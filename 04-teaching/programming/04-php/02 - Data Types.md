
# Rust integer turlari

| Turi | Hajmi | Minimal qiymat | Maksimal qiymat |
|------|-------|----------------|-----------------|
| `i8` | 8-bit | -128 | 127 |
| `u8` | 8-bit | 0 | 255 |
| `i16` | 16-bit | -32 768 | 32 767 |
| `u16` | 16-bit | 0 | 65 535 |
| `i32` | 32-bit | -2 147 483 648 | 2 147 483 647 |
| `u32` | 32-bit | 0 | 4 294 967 295 |
| `i64` | 64-bit | -9 223 372 036 854 775 808 | 9 223 372 036 854 775 807 |
| `u64` | 64-bit | 0 | 18 446 744 073 709 551 615 |
| `i128` | 128-bit | -170 141 183 460 469 231 731 687 303 715 884 105 728 | 170 141 183 460 469 231 731 687 303 715 884 105 727 |
| `u128` | 128-bit | 0 | 340 282 366 920 938 463 463 374 607 431 768 211 455 |
| `isize` | Arxitekturaga bog'liq | 64-bit tizimda `i64` bilan bir xil, 32-bit tizimda `i32` bilan bir xil | 64-bit tizimda `i64` bilan bir xil, 32-bit tizimda `i32` bilan bir xil |
| `usize` | Arxitekturaga bog'liq | 64-bit tizimda `u64` bilan bir xil, 32-bit tizimda `u32` bilan bir xil | 64-bit tizimda `u64` bilan bir xil, 32-bit tizimda `u32` bilan bir xil |

> **Eslatma:** `i` bilan boshlanadigan turlar ishorali (manfiy va musbat sonlar), `u` bilan boshlanadiganlari ishorasiz (faqat 0 va musbat sonlar). `n` bitli ishorali tur diapazoni `-2^(n-1)` dan `2^(n-1) - 1` gacha, ishorasiz tur diapazoni esa `0` dan `2^n - 1` gacha.