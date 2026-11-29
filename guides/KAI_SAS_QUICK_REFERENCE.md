# KAI — ringkasan SAS (Bahasa Indonesia)
Ringkasan tutor berdasarkan KOMPAS panjang 31 halaman dan fokus SAS 15 halaman yang dibahas sebelumnya. Kisi-kisi resmi KAI belum tersedia pada sumber tersebut. Materi Python 3.10+.
## Algoritma
Al-Khwarizmi; Knuth aturan terbatas; David Bolton prosedur dengan output; Markov proses terdefinisi; Horowitz/Sahni input (nol atau lebih), output (minimal satu), definiteness (jelas), finiteness (berakhir), effectiveness (dapat dikerjakan). Sequential, selection, looping; header/deklarasi/body; natural language, pseudocode, flowchart. Terminator oval; proses persegi panjang; input/output jajar genjang; decision belah ketupat; preparation segi enam; connector lingkaran, off-page pentagon; subprogram persegi panjang bergaris ganda; panah alur. Jenis sistem/dokumen/skematik/program/proses.
## Python
Guido van Rossum, 1991; high-level, interpreted, open source, multiplatform, case-sensitive. .py, interpreter menjalankan kode, IDE/editor menulis, terminal perintah. # komentar; triple quote literal string/docstring. Blok memakai colon dan indentasi. Variabel awal huruf/underscore, bukan angka/keyword. int, float, str, bool, complex; list mutable, tuple immutable, set unik tidak berurutan, dict key-value; hex adalah int. input() mengembalikan string. int(3.9)=3; int("3.9") ValueError; "5"+"3"="53"; "5"+3 TypeError. SyntaxError, IndentationError, NameError, TypeError, ValueError, ZeroDivisionError.
## Operator dan konversi
+ - * / // % **; / float untuk int/float, // floor (−7//2=−4); % sisa, ** pangkat, ^ XOR. = assignment, == equality, !=, >,<,>=,<=; compound += dst. and, or, not. NAND negasi AND; NOR negasi OR; XOR berbeda. Bitwise & AND, | OR, ^ XOR, ~x=−x−1, << kali 2^n, >> floor bagi 2^n. 60 & 13=12; OR=61; XOR=49; ~60=−61.
Biner basis 2 0b, oktal 8 0o, desimal 10, hex 16 0x; A–F=10–15. Ke desimal jumlah digit×basis^posisi; sebaliknya bagi berulang dan baca sisa dari bawah. Biner→oktal 3 bit, hex 4 bit.
Prioritas: parentheses; ** (kanan ke kiri); unary + - ~; * / // %; + -; shifts; &; ^; |; comparisons; not; and; or. 2**3**2=512.
math import: sqrt(25)=5.0, pow(2,3)=8.0, ceil(-3.7)=-3, floor(-3.7)=-4, trunc(-3.7)=-3, factorial(5)=120, gcd(12,18)=6, isqrt(26)=5, log/log2/log10, pi/e/tau/inf/nan, radians/degrees, trig input radians.
## Percabangan dan loop
if/elif/else hanya cabang benar pertama; if terpisah semua diuji; nested if sesuai indentasi; ternary a if kondisi else b. match-case Python 3.10+, case _ default, | pola alternatif. def fungsi, parameter vs argumen, return nilai (tanpa return eksplisit None); split() memecah string.
range(start,stop,step) stop tidak termasuk, step tidak boleh 0. range(5)=0..4; range(9,1,-3)=9,6,3. break berhenti seluruh loop saat ini; continue melewati sisa iterasi. while cek sebelum iterasi; ubah variabel agar berakhir. Trace setiap perubahan nilai dan lokasi print.
Contoh while n=2; while n<=20: n*=3; print(n) di luar →54.
Latihan 50 soal (30 teori + 20 coding) sudah diberikan dalam chat, belum diarsipkan sebagai HTML.
