# Sistem Çağrıları: strace ile Dosya Okuma Programının İzlenmesi

Bu projede, kendi yazdığım basit bir C dosya okuma programının çalışırken çekirdekten hangi hizmetleri hangi sırayla istediği `strace` aracıyla izlenmiştir.

- **Ad Soyad:** Hayrunisa Ezgi Bilge
- **Öğrenci No:** 264410035
- **Bölüm:** Bilgisayar Mühendisliği (1. sınıf)
- **Tarih:** 10.12.2026

## 1. Proje başlığı
Sistem çağrıları

## 2. Amaç
Bir programın dosya açma, okuma, yazma ve kapatma işlemlerini işletim sistemi çekirdeği aracılığıyla nasıl yaptığını gözlemlemek, çağrı dizisini tablolaştırmak ve beklenen davranışla karşılaştırmak.

## 3. Önerilen araç
`strace`: bir programın yaptığı sistem çağrılarını sırasıyla listeleyen Linux aracı.

## 4. Dosyalar

| Dosya | Açıklama |
|---|---|
| `oku.c` | İzlenen C programı |
| `veri.txt` | Okunan örnek metin dosyası (26 bayt) |
| `iz.txt` | `strace` çıktısı (normal çalışma) |
| `hata.txt` | `strace` çıktısı (`veri.txt` yokken) |

## 5. Ortam
- Cihaz: Android tablet (aarch64)
- Uygulama: Termux
- Derleyici: clang 21.1.8
- strace sürümü: 7.3
- Çekirdek sürümü (`uname -r`): 4.19.152-perf-28692233-abT737JXS9DYF1

## 6. Yöntem ve uygulama adımları

**Kurulum (Termux):**
```bash
pkg update
pkg install clang strace nano
```

**Okunacak dosyanın oluşturulması:**
```bash
echo "Merhaba sistem cagrilari!" > veri.txt
```

**Program (`oku.c`):**
```c
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

int main(void) {
    char buf[16];
    ssize_t n;
    int fd = open("veri.txt", O_RDONLY);
    if (fd < 0) { perror("open"); return 1; }
    while ((n = read(fd, buf, sizeof buf)) > 0)
        if (write(STDOUT_FILENO, buf, n) != n) { perror("write"); return 1; }
    if (n < 0) { perror("read"); return 1; }
    close(fd);
    return 0;
}
```

**Derleme ve çalıştırma:**
```bash
clang -Wall -o oku oku.c
./oku
```

**İzleme:**
```bash
strace -o iz.txt ./oku          # çağrı dizisi
wc -l iz.txt                    # satır sayısı
grep -A20 veri.txt iz.txt       # programın kendi kodundan gelen çağrılar
strace -c ./oku                 # çağrı sayımı
```

**Hata denemesi (dosya yokken):**
```bash
mv veri.txt yedek.txt
strace -o hata.txt ./oku
grep -A3 veri.txt hata.txt
mv yedek.txt veri.txt
```

## 7. Beklenen somut çıktı: çağrı dizisi tablosu

| Sıra | Çağrı | Dönüş | Açıklama |
|---|---|---|---|
| 1 | `openat(AT_FDCWD, "veri.txt", O_RDONLY)` | 3 | Dosya açıldı |
| 2 | `read(3, …, 16)` | 16 | İlk 16 bayt okundu |
| 3 | `write(1, …, 16)` | 16 | Ekrana yazıldı |
| 4 | `read(3, …, 16)` | 10 | Kalan 10 bayt okundu |
| 5 | `write(1, …, 10)` | 10 | Ekrana yazıldı |
| 6 | `read(3, "", 16)` | 0 | Dosya sonu |
| 7 | `close(3)` | 0 | Dosya kapatıldı |
| 8 | `mprotect(…)` (2 kez) | 0 | Bellek izni değiştirilip geri alındı |
| 9 | `exit_group(0)` | ? | Program sonlandı |

**Dosya bulunamadığında:**

| Çağrı | Dönüş | Açıklama |
|---|---|---|
| `openat(AT_FDCWD, "veri.txt", O_RDONLY)` | `-1 ENOENT` | Dosya yok |
| `write(2, "open: No such file or directory\n", 32)` | 32 | Hata mesajı hata çıkışına yazıldı |

**Çağrı sayımı (`strace -c`):** toplam 849 çağrı, 39 hata. En sık çağrılar: `mmap` (178), `prctl` (110), `mprotect` (90), `munmap` (85), `read` (61), `openat` (57). `iz.txt` dosyası 851 satırdır.

## 8. Sonuç ve değerlendirme

### Bulguların beklenen davranışla karşılaştırılması

| Beklenen | Gözlenen |
|---|---|
| Dosya `open` ile açılır | Çekirdek çağrısı `openat` olarak göründü |
| 26 bayt, 16 baytlık tampon: 3 `read` (16, 10, 0) | Beklendiği gibi |
| 2 `write` | Beklendiği gibi |
| Dosya yoksa hata verilir | `ENOENT` döndü, mesaj hata çıkışına (2) yazıldı |
| Az sayıda çağrı | Toplam 849 çağrı ve 39 hata görüldü |

### Çıkarımlar
1. Kaynak koddaki işlev adı ile sistem çağrısının adı farklı olabilir (`open` → `openat`).
2. Dosya işini yapan çağrılar, toplam 849 çağrının çok küçük bir bölümüdür; geri kalanı çoğunlukla programın başlangıç ve kapanış işlemlerine aittir.
3. Dosya sonu, `read` çağrısının 0 döndürmesiyle anlaşılır.
4. İzdeki hata satırları programın başarısız olduğu anlamına gelmez; 39 hataya rağmen program 0 koduyla bitti.

### Sınırlılıklar
- Deney tek cihazda ve tek küçük dosyayla yapıldı.
- Başlangıç çağrıları ve 39 hata tek tek incelenmedi.
- Farklı tampon boyutları denenmedi.
- `strace` programı yavaşlattığı için ölçülen süreler gerçek performansı göstermez.
- `strace` yalnızca sistem çağrılarını gösterir, programın iç işlemlerini göstermez.
