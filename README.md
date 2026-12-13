# Tiny RLE
![size](https://img.shields.io/github/repo-size/khaliefk/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e-kejar1213) ![license](https://img.shields.io/github/license/khaliefk/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e-kejar1213) ![commit](https://img.shields.io/github/last-commit/khaliefk/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e-kejar1213)

Encoder: run-length encoding memampatkan deretan byte berulang menjadi pasangan count+value, sehingga data repetitif menyusut drastis tanpa kehilangan informasi (lossless).
Decoder membalik proses itu: baca pasangan count+value, lalu tulis value sebanyak count kali sampai data asli utuh lagi.
