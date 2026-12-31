# Kode cepat

Kebanyakan program menunggu disk, database, atau jaringan, dan tidak ada isi halaman ini yang menolongnya. Halaman ini
untuk bagian yang menghitung: mengurutkan, mencari, menelusuri array. Ukur dulu, ubah satu tempat, ukur lagi.

Semua angka dari satu laptop Windows 11 (Core Ultra 7 258V) pada 31 Desember 2026: program NativeAOT dengan bawaan
`--opt size`, satu utas, putaran tercepat dari beberapa. Mesinnya sedang dipakai, jadi baca rasionya, bukan milidetiknya.
Kodenya ada di repositori DotCure, di `benchmarks/algorithms`.

## Mengurutkan angka

```csharp
Array.Sort(numbers);       // CURE5001
CureSort.Sort(numbers);    // urutannya sama
```

Di program native, .NET mengurutkan angka dengan memanggil delegate untuk tiap perbandingan. `CureSort` membandingkan
langsung bila angkanya sedikit, dan memakai radix sort, yang sama sekali tidak membandingkan, bila banyak.

Berapa kali lebih cepat dari `Array.Sort`, angka acak:

| Tipe | 100 angka | 1.000 | 10.000 | 500.000 |
|---|---:|---:|---:|---:|
| `int` | 1,4× | 7,6× | 8,9× | 12× |
| `long` | 1,2× | 3,4× | 3,5× | 6,7× |
| `double` | 1,3× | 4,5× | 3,9× | 5,8× |
| `float` | 1,3× | 6,8× | 11× | 15× |
| `byte` | 9,6× | 19× | 26× | 30× |

Di JIT, 500.000 `int` menjadi 10× lebih cepat.

- Ia menerima array, `List<T>`, atau `Span<T>` berisi bilangan bulat, `char`, `float`, atau `double`. Yang lain melempar
  `NotSupportedException`; tetap pakai `Array.Sort` di sana, juga untuk string, tipe buatanmu, dan urutan buatanmu.
- Mulai 32 sampai 256 angka, tergantung tipenya, ia meminjam buffer kedua sebesar datanya.
- Ia satu berkas sumber di folder `cure/` proyekmu dan tidak ikut ke program bila tidak dipanggil.
  `<CureSort>false</CureSort>` di berkas proyek membuangnya sama sekali.
- Proyek buatan `cure` yang lebih lama mendapatnya lewat [`cure upgrade`](/id/reference/cli#cure-upgrade).

## Cabang yang tidak bisa ditebak

Prosesor menebak ke mana sebuah `if` akan pergi. Di loop atas data acak setengah tebakannya salah, dan tiap yang salah
lebih mahal daripada pekerjaannya sendiri. .NET membiarkan cabang seperti itu di dalam loop; kompiler Go, Rust, dan
Java mengubah yang satu ini menjadi hitungan. Kamu bisa melakukannya dengan tangan:

```csharp
// sebelum: dua cabang yang tergantung data
v = x == y ? diag + 1 : Math.Max(up, left);

// sesudah: topeng yang seluruhnya satu atau seluruhnya nol
int same = ((x ^ y) - 1) >> 31;             // -1 bila sama, untuk nilai 0 sampai 2^31 - 1
int more = (left - up) >> 31;               // -1 bila up > left, selama selisihnya muat di int
int max  = (up & more) | (left & ~more);
v = ((diag + 1) & same) | (max & ~same);
```

Pada pencarian subsekuens bersama terpanjang dari dua deret acak berisi 2.000, ini 1,7× lebih cepat. Kodenya lebih sulit dibaca, jadi tempatnya hanya di loop terdalam, di samping tes yang membandingkannya dengan
versi yang mudah dibaca. Bila datanya teratur, prosesor menebak dengan baik dan tidak ada yang bisa dihemat.

## Simpul yang berdampingan

Pohon dari simpul `class` tersebar di memori: tiap langkah bisa menunggu potongan memori baru. Simpan simpulnya sebagai
struct di satu array, dan jadikan indeks sebagai tautannya:

```csharp
struct Slot { public int Key, Left, Right; }   // 0 berarti: tidak ada anak

static bool Contains(Slot[] slots, int key)
{
    int n = 1;
    while (n != 0)
    {
        ref Slot slot = ref slots[n];
        if (key == slot.Key) return true;
        n = key < slot.Key ? slot.Left : slot.Right;
    }
    return false;
}
```

Menyisipkan 300.000 kunci acak ke pohon pencarian lalu mencari 600.000 menjadi 1,8× lebih cepat dengan cara ini. Harganya: array itu harus cukup besar atau diperbesar, dan menghapus simpul meninggalkan lubang yang harus kamu
urus sendiri.

## Beberapa angka sekaligus

.NET tidak mengubah loop biasa menjadi instruksi vektor. `Vector<T>` bisa, dan lebarnya mengikuti prosesor yang
dituju saat program dikompilasi:

```csharp
int j = 0, width = Vector<double>.Count;
var factor = new Vector<double>(t);
for (; j <= row.Length - width; j += width)
    (new Vector<double>(row[j..]) + factor * new Vector<double>(source[j..])).CopyTo(row[j..]);
for (; j < row.Length; j++) row[j] += t * source[j];   // sisanya
```

Mengalikan dua matriks 200×200, dibanding loop biasa:

| | Kali lebih cepat |
|---|---:|
| `Vector<double>` | 1,7× |
| `Vector<double>` dan `cure publish --cpu v3` | 2,5× |
| loop biasa dengan `--cpu v3` | tidak ada |

`--cpu v3` membuat program membutuhkan prosesor 2013 ke atas: lihat [`--cpu`](/id/reference/cli#cpu). Pilih bila kamu
tahu mesin tempatnya akan berjalan.

Lihat dulu yang sudah ada di .NET: `span.IndexOf`, `span.Contains`, dan `span.Count` memakai vektor dengan sendirinya,
begitu juga `TensorPrimitives` (paket `System.Numerics.Tensors`) untuk jumlah, perkalian, dan nilai terbesar.

## Opsi build

Sembilan program kecil (pengurutan, pohon, hash map, jalur terpendek, matriks, bilangan prima, perbandingan teks, rekursi),
dibanding `--opt size`:

| | `balanced` | `speed` |
|---|---:|---:|
| rata-rata kesembilannya (geometrik) | 4% lebih cepat | 6% lebih cepat |
| yang paling untung: fungsi yang hanya memanggil dirinya sendiri | 1,2× | 1,8× |

Delapan lainnya berselisih paling besar 12%, ke dua arah, kira-kira sebesar goyangan mesinnya sendiri. Jadi `size` tetap
bawaan. Bila programmu menghabiskan waktu memanggil fungsi yang sangat kecil, ukur dengan `--opt speed`.
