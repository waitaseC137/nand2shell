# 🧰 Ekstralar

> Repo NandGame'e odaklanmadan önce burada duran seriler. Ana yol
> [Şalterden Bilgisayara](../nandgame/konu_anlatimlari/salterden_bilgisayara/00_buradan_basla.md);
> buradakiler onun dışında, kendi başına okunabilen ek dersler ve çözümler.
>
> Dosyalar [`tam-hali-2026-09-27`](https://github.com/waitaseC137/nand2shell/tree/tam-hali-2026-09-27)
> etiketindeki hâlleriyle geri getirildi. Sitede (GitHub Pages) yayında değiller; yalnızca repoda okunuyorlar.

---

## 🖥️ Linux Komutları

| Dosya | Komutlar |
|---|---|
| [dosya_sistemi.md](./konu_anlatimlari/linux_komutlari/dosya_sistemi.md) | `pwd` `ls` `cd` `cat` `file` `find` `mkdir` `cp` `mv` `touch` `mktemp` `du` |
| [metin_isleme.md](./konu_anlatimlari/linux_komutlari/metin_isleme.md) | `grep` `sort` `uniq` `strings` `cut` `tr` `diff` `echo` `md5sum` `wc` `head` `tail` |
| [sikistirma_encoding.md](./konu_anlatimlari/linux_komutlari/sikistirma_encoding.md) | `base64` `xxd` `gzip` `bzip2` `tar` `zip` |
| [ag.md](./konu_anlatimlari/linux_komutlari/ag.md) | `ssh` `scp` `nc` `openssl` `nmap` `curl` `wget` |
| [izinler_kullanici.md](./konu_anlatimlari/linux_komutlari/izinler_kullanici.md) | `chmod` `chown` `whoami` `id` `su` `sudo` `groups` `SUID/SGID` |
| [surec_shell.md](./konu_anlatimlari/linux_komutlari/surec_shell.md) | `\|` `>` `>>` `&` `jobs` `fg` `$()` `for` `alias` `export` |
| [git.md](./konu_anlatimlari/linux_komutlari/git.md) | `git clone` `log` `show` `branch` `checkout` `tag` `add` `commit` `push` |

---

## 🔬 Binary Analizi ve Tersine Mühendislik

| Dosya | Komutlar / Kavramlar |
|---|---|
| [baslamadan_once_on_bilgiler.md](./konu_anlatimlari/leviathan_komutlari/baslamadan_once_on_bilgiler.md) | Leviathan'a başlamadan önce: SSH bağlantısı, oyun mantığı, ön gereksinimler, keşif refleksi |
| [leviathan_ne_ogretiyor.md](./konu_anlatimlari/leviathan_komutlari/leviathan_ne_ogretiyor.md) | Leviathan'ın dersleri: info disclosure, command injection, symlink/TOCTOU, encoding≠güvenlik, seviye→kavram haritası |
| [dosya_izinleri_suid.md](./konu_anlatimlari/leviathan_komutlari/dosya_izinleri_suid.md) | `chmod` `find -perm` `whoami` `SUID` privilege escalation |
| [binary_analizi.md](./konu_anlatimlari/leviathan_komutlari/binary_analizi.md) | `file` `strings` `xxd` `od` binary→ASCII |
| [ltrace_strace.md](./konu_anlatimlari/leviathan_komutlari/ltrace_strace.md) | `ltrace` `strace` `strcmp` `fopen` `access` `system` |
| [sembolik_linkler.md](./konu_anlatimlari/leviathan_komutlari/sembolik_linkler.md) | `ln -s` `readlink` TOCTOU açığı |
| [gdb.md](./konu_anlatimlari/leviathan_komutlari/gdb.md) | `disassemble` `break` `run` `info registers` `x` `print/d` |
| [brute_force_bash.md](./konu_anlatimlari/leviathan_komutlari/brute_force_bash.md) | `for` döngüsü, koşullar, PIN brute force |

---

## 🌐 Web Güvenliği

| Dosya | Konular |
|---|---|
| [01_html_kaynak_ve_devtools.md](./konu_anlatimlari/web_guvenligi/01_html_kaynak_ve_devtools.md) | HTML kaynak kodu, Developer Tools, gizli alanlar |
| [02_http_protokolu.md](./konu_anlatimlari/web_guvenligi/02_http_protokolu.md) | HTTP istek/cevap yapısı, metodlar, header'lar |
| [03_robots_ve_dizin_kesfi.md](./konu_anlatimlari/web_guvenligi/03_robots_ve_dizin_kesfi.md) | robots.txt, dizin keşfi, gizli yollar |
| [04_cookie_manipulasyonu.md](./konu_anlatimlari/web_guvenligi/04_cookie_manipulasyonu.md) | Cookie yapısı, manipülasyon, güvenlik bayrakları |
| [05_php_kaynak_kodu.md](./konu_anlatimlari/web_guvenligi/05_php_kaynak_kodu.md) | PHP kaynak kodu okuma, include, açık kaynak analizi |
| [06_encoding_ve_obfuscation.md](./konu_anlatimlari/web_guvenligi/06_encoding_ve_obfuscation.md) | Base64, hex, URL encoding, obfuscation teknikleri |
| [07_command_injection.md](./konu_anlatimlari/web_guvenligi/07_command_injection.md) | Command injection, `;` `\|` `$()` ile komut zincirleme |
| [08_lfi_ve_path_traversal.md](./konu_anlatimlari/web_guvenligi/08_lfi_ve_path_traversal.md) | LFI, path traversal, `../` ile dizin atlama |
| [09_xor_sifrelemesi.md](./konu_anlatimlari/web_guvenligi/09_xor_sifrelemesi.md) | XOR şifreleme, known-plaintext saldırısı |
| [10_dosya_yukleme_bypass.md](./konu_anlatimlari/web_guvenligi/10_dosya_yukleme_bypass.md) | Dosya yükleme bypass, MIME type, uzantı manipülasyonu |
| [11_sql_injection.md](./konu_anlatimlari/web_guvenligi/11_sql_injection.md) | SQL injection temelleri, `' OR 1=1`, UNION saldırısı |
| [12_blind_sql_injection.md](./konu_anlatimlari/web_guvenligi/12_blind_sql_injection.md) | Blind SQLi, boolean tabanlı, karakter karakter çekme |
| [13_command_injection_ileri.md](./konu_anlatimlari/web_guvenligi/13_command_injection_ileri.md) | İleri command injection, grep bypass, filtre aşma |
| [14_session_brute_force.md](./konu_anlatimlari/web_guvenligi/14_session_brute_force.md) | Session ID brute-force, tahmin edilebilir token saldırısı |
| [15_session_ve_newline_injection.md](./konu_anlatimlari/web_guvenligi/15_session_ve_newline_injection.md) | PHP session manipülasyonu, newline injection |
| [16_http_redirect_bypass.md](./konu_anlatimlari/web_guvenligi/16_http_redirect_bypass.md) | HTTP yönlendirme bypass, 302 öncesi içerik okuma |
| [17_php_type_juggling.md](./konu_anlatimlari/web_guvenligi/17_php_type_juggling.md) | PHP type juggling, loose comparison zafiyetleri |
| [18_php_object_injection.md](./konu_anlatimlari/web_guvenligi/18_php_object_injection.md) | PHP object injection, deserialization, magic method |
| [19_sql_truncation.md](./konu_anlatimlari/web_guvenligi/19_sql_truncation.md) | SQL truncation, VARCHAR kesme, kullanıcı taklit saldırısı |
| [20_ecb_mode_zafiyeti.md](./konu_anlatimlari/web_guvenligi/20_ecb_mode_zafiyeti.md) | ECB mode zafiyeti, blok kesme/yapıştırma saldırısı |
| [21_perl_rce.md](./konu_anlatimlari/web_guvenligi/21_perl_rce.md) | Perl `open()` injection, RCE, pipe karakteri |
| [22_perl_cgi_param_bypass.md](./konu_anlatimlari/web_guvenligi/22_perl_cgi_param_bypass.md) | Perl CGI `param()` array bypass, DBI `quote()` atlatma |
| [23_log_poisoning.md](./konu_anlatimlari/web_guvenligi/23_log_poisoning.md) | Log poisoning, User-Agent injection, LFI + PHP RCE |
| [24_phar_deserialization.md](./konu_anlatimlari/web_guvenligi/24_phar_deserialization.md) | Phar deserialization, `phar://` wrapper, dosya yükleme + LFI RCE |

---

## 🔐 Kriptografi

| Dosya | Konular |
|---|---|
| [krypton_komutlar_ve_kavramlar.md](./konu_anlatimlari/kriptografi/krypton_komutlar_ve_kavramlar.md) | `wc -c` `sort -nr` `tr -cd` `for {A..Z}` `python3 -c` · Caesar · Frekans Analizi · Vigenère · Kasiski · Stream Cipher/XOR |

---

## ⚙️ x86 Assembly (sıfırdan)

> ✅ **Bu kurs tam (00–20).** Makine modelinden başlayıp aritmetik · akış (jmp/döngü) · stack · fonksiyon · sistem çağrıları · C köprüsüne kadar; içindeki **her program gerçek makinede çalıştırılarak doğrulandı.**
>
> 🧭 **Yeni mi başlıyorsun?** → [00_buradan_basla.md](./konu_anlatimlari/x86_assembly/00_buradan_basla.md) — assembly'yi *yazarak* gerçekten sıfırdan öğrenmek isteyenler için. Binary Exploitation'ın derin ön hazırlığıdır ("önce işçiye emir vermeyi öğren, sonra emri bük").

| Dosya | Konular |
|---|---|
| [00_buradan_basla.md](./konu_anlatimlari/x86_assembly/00_buradan_basla.md) | Kurs haritası, zihin modeli, çalışma yöntemi |
| [01_bilgisayar_nedir.md](./konu_anlatimlari/x86_assembly/01_bilgisayar_nedir.md) | Numaralı kutular + işçi; "çalışmak" ne demek |
| [02_terminal_ile_tanisma.md](./konu_anlatimlari/x86_assembly/02_terminal_ile_tanisma.md) | Terminal, komut yazma, çıktı okuma |
| [03_sayilar_ikilik_onaltilik.md](./konu_anlatimlari/x86_assembly/03_sayilar_ikilik_onaltilik.md) | İkilik/onaltılık — makinenin saydığı gibi saymak |
| [04_bellek_ve_registerlar.md](./konu_anlatimlari/x86_assembly/04_bellek_ve_registerlar.md) | Bellek (kutular) + register (işçinin elleri); AL/AH/EAX |
| [05_kurulum_ve_ilk_program.md](./konu_anlatimlari/x86_assembly/05_kurulum_ve_ilk_program.md) | nasm/ld/gdb kurulumu, yaz→çevir→çalıştır zinciri |
| [06_ilk_gercek_program.md](./konu_anlatimlari/x86_assembly/06_ilk_gercek_program.md) | `mov` ile register'a değer, çıkış kodu, `echo $?` |
| [07_gdb_tek_adim.md](./konu_anlatimlari/x86_assembly/07_gdb_tek_adim.md) | GDB'de tek adım (`starti` / `si`), register'ları canlı izleme, `eip` |
| [08_mov_ve_bellek.md](./konu_anlatimlari/x86_assembly/08_mov_ve_bellek.md) | `[...]` bellek adresleme, `section .data`, AL/BIRAK, ilk pointer takibi (`[ebx]`) |
| [08.5_little_endian.md](./konu_anlatimlari/x86_assembly/08.5_little_endian.md) | Belleğe byte byte bakmak; "aynen ters" byte sırası (little-endian) |
| [09_aritmetik.md](./konu_anlatimlari/x86_assembly/09_aritmetik.md) | `add`/`sub`/`inc`/`dec`; two's complement (eksi sayılar); al-işle-bırak dansının tamamı |
| [10_bayraklar_ve_cmp.md](./konu_anlatimlari/x86_assembly/10_bayraklar_ve_cmp.md) | Bayraklar (ZF/SF), `cmp` ve `test`; kararın ham maddesi |
| [11_ziplamalar.md](./konu_anlatimlari/x86_assembly/11_ziplamalar.md) | `jmp`/`jz`/`jnz`/`jl`/`jg`; düz akışı kırmak, çift-tek programı |
| [12_donguler.md](./konu_anlatimlari/x86_assembly/12_donguler.md) | Geri zıplama + sayaç = döngü; 1..N toplamı, tekrarlı toplamayla çarpma |
| [13_bit_islemleri.md](./konu_anlatimlari/x86_assembly/13_bit_islemleri.md) | `and`/`or`/`xor`/`shl`/`shr`; `xor eax,eax`=sıfırla; `test`=`and` |
| [14_stack.md](./konu_anlatimlari/x86_assembly/14_stack.md) | `push`/`pop`, `esp`, LIFO; stack neden aşağı büyür (işçinin not defteri) |
| [15_call_ve_ret.md](./konu_anlatimlari/x86_assembly/15_call_ve_ret.md) | Fonksiyonlar, dönüş adresi; `call`=`push`+`jmp`, `ret`=`pop` |
| [16_calling_convention.md](./konu_anlatimlari/x86_assembly/16_calling_convention.md) | cdecl: argüman geçme, dönüş değeri, `ebp` çıpası, prologue/epilogue |
| [17_sistem_cagrilari.md](./konu_anlatimlari/x86_assembly/17_sistem_cagrilari.md) | `int 0x80`, syscall numaraları; ekrana "Merhaba Dünya" (`sys_exit` borcu ödenir) |
| [18_ilk_etkilesimli_program.md](./konu_anlatimlari/x86_assembly/18_ilk_etkilesimli_program.md) | `sys_read` + `section .bss`; isim soran, selamlayan etkileşimli program |
| [19_c_ile_assembly_koprusu.md](./konu_anlatimlari/x86_assembly/19_c_ile_assembly_koprusu.md) | `gcc -S` ile derlenmiş kodda tanıdık kalıpları görmek (`x*8`→`shl`) |
| [20_buradan_nereye.md](./konu_anlatimlari/x86_assembly/20_buradan_nereye.md) | 64-bit'e geçiş, tersine mühendislik, binary exploitation, ileri kaynaklar |

*(Ara dersler 01.5 / 04.5 / 05.5 kurs içinde bağlı. Seri tamamlandı: 00–20.)*

---

## 💥 Binary Exploitation

> 🧭 **Yeni mi başlıyorsun?** Önce buradan başla → [00_buradan_basla.md](./konu_anlatimlari/binary_exploitation/00_buradan_basla.md) — assembly bilmeyenler için giriş, minimum komut sözlüğü, little-endian tuzağı, uçtan uca ilk exploit ve dosyaların okuma sırası.

| Dosya | Konular |
|---|---|
| [00_x86_assembly_temelleri.md](./konu_anlatimlari/binary_exploitation/00_x86_assembly_temelleri.md) | Register'lar, veri tipleri, MOV/LEA/aritmetik komutlar, PUSH/POP, CALL/RET, calling convention, prologue/epilogue |
| [00b_gdb_ile_assembly_okumak.md](./konu_anlatimlari/binary_exploitation/00b_gdb_ile_assembly_okumak.md) | Assembly→C çevirme yöntemi, yaygın kalıplar (memset/memcpy/strlen/switch), GDB komut referansı |
| [01_bellek_ve_memory_layout.md](./konu_anlatimlari/binary_exploitation/01_bellek_ve_memory_layout.md) | Stack yapısı, değişken komşuluğu, buffer overflow mantığı, `x/20wx $esp` |
| [02_little_endian.md](./konu_anlatimlari/binary_exploitation/02_little_endian.md) | Byte sırası, `0xdeadbeef` → `\xef\xbe\xad\xde`, `struct.pack`, 32 vs 64-bit farkı |
| [03_eip_register_kontrolu.md](./konu_anlatimlari/binary_exploitation/03_eip_register_kontrolu.md) | CALL/RET mekanizması, saved EIP, cyclic pattern ile offset, GDB doğrulama |
| [04_shellcode_ve_nop_sled.md](./konu_anlatimlari/binary_exploitation/04_shellcode_ve_nop_sled.md) | Shellcode anatomy, NOP sled, env var adres bulma, program adı kaydırma, `(payload; cat)` |
| [05_format_string.md](./konu_anlatimlari/binary_exploitation/05_format_string.md) | `printf(buf)` açığı, `%x` ile bellek sızdırma, `%n` ile yazma, `%hn` iki kademeli yazma |
| [06_return_to_libc_ve_fonksiyon_pointer.md](./konu_anlatimlari/binary_exploitation/06_return_to_libc_ve_fonksiyon_pointer.md) | NX koruması, `system()+exit()+"/bin/sh"` zinciri, fonksiyon pointer manipülasyonu |
| [07_sembolik_link.md](./konu_anlatimlari/binary_exploitation/07_sembolik_link.md) | `ln -s`, TOCTOU race condition, `access()`+`open()` arası race window exploit |
| [08_pointer_manipulation.md](./konu_anlatimlari/binary_exploitation/08_pointer_manipulation.md) | Pointer üzerinden bellek okuma, dolaylı erişim, program akışını yönlendirme |
| [09_got_plt_overwrite.md](./konu_anlatimlari/binary_exploitation/09_got_plt_overwrite.md) | GOT/PLT mekanizması, dinamik linking, format string `%n` ile arbitrary write |

### İleri Konular (Behemoth · Utumno · Maze)

| Dosya | Konular | Oyun |
|---|---|---|
| [10_bellek_korumalari_ve_checksec.md](./konu_anlatimlari/binary_exploitation/10_bellek_korumalari_ve_checksec.md) | NX, ASLR, Stack Canary, PIE, RELRO + `checksec`, karar ağacı | Hepsi |
| [11_integer_bug_truncation_signedness.md](./konu_anlatimlari/binary_exploitation/11_integer_bug_truncation_signedness.md) | Truncation (16/8-bit), signed/unsigned bypass, `×4` wraparound | Utumno 4/6, Maze 7 |
| [12_dinamik_linker_ve_kutuphane_hijacking.md](./konu_anlatimlari/binary_exploitation/12_dinamik_linker_ve_kutuphane_hijacking.md) | DT_NEEDED göreli yol, LD_PRELOAD, AT_SECURE, constructor | Maze 1, Utumno 0 |
| [13_ptrace_anti_debugging.md](./konu_anlatimlari/binary_exploitation/13_ptrace_anti_debugging.md) | `PTRACE_TRACEME`, auto-continue tracer, `setsid` | Maze 5 |
| [14_self_modifying_code_ve_mprotect.md](./konu_anlatimlari/binary_exploitation/14_self_modifying_code_ve_mprotect.md) | `mprotect` RWX, runtime XOR decrypt, sihirli sabitler | Maze 3, Behemoth 6 |
| [15_elf_formati_ve_parser_zafiyetleri.md](./konu_anlatimlari/binary_exploitation/15_elf_formati_ve_parser_zafiyetleri.md) | ELF header alanları, güvenilmeyen boyut → parser overflow | Maze 7 |
| [16_file_yapisi_fsop.md](./konu_anlatimlari/binary_exploitation/16_file_yapisi_fsop.md) | `_IO_FILE`, `fp` overwrite, vtable check, write-what-where | Maze 6 |
| [17_setjmp_longjmp_ptr_mangle.md](./konu_anlatimlari/binary_exploitation/17_setjmp_longjmp_ptr_mangle.md) | `jmp_buf`, PTR_MANGLE, ebp-pivot bypass | Utumno 7 |
| [18_ag_servisi_exploitasyonu.md](./konu_anlatimlari/binary_exploitation/18_ag_servisi_exploitasyonu.md) | socket/bind/fork server, soket üzerinden exploit, UDP sniffing | Maze 8, Behemoth 5 |
| [19_setuid_yetki_dususu_ve_p_bayragi.md](./konu_anlatimlari/binary_exploitation/19_setuid_yetki_dususu_ve_p_bayragi.md) | ruid/euid/suid, `setresuid`, yetki düşürme, `#!/bin/sh -p`, setuid script | Maze 4 + Hepsi |

---

## 👾 Yazılım Katmanındaki CWE'ler

> NandGame CWE haritasına girmeyen, işletim sistemi ve yazılım katmanındaki zayıflıklar.
> Haritanın kendisi: [nandgame/konu_anlatimlari/cwe](../nandgame/konu_anlatimlari/cwe/README.md).

| Dosya | Zayıflık |
|---|---|
| [cwe_59.md](./konu_anlatimlari/cwe/cwe_59.md) | CWE-59 — Link Following (sembolik bağ takibi) |
| [cwe_77.md](./konu_anlatimlari/cwe/cwe_77.md) | CWE-77 — Command Injection |
| [cwe_78.md](./konu_anlatimlari/cwe/cwe_78.md) | CWE-78 — OS Command Injection |
| [cwe_367.md](./konu_anlatimlari/cwe/cwe_367.md) | CWE-367 — TOCTOU Race Condition |
| [cwe_706.md](./konu_anlatimlari/cwe/cwe_706.md) | CWE-706 — Use of Incorrectly-Resolved Name or Reference |

---

## 🎮 OverTheWire Çözümleri

> Bandit, Natas, Leviathan, Krypton, Narnia, Behemoth, Utumno, Maze ve Vortex için
> seviye seviye çözüm rehberleri → [overthewire/WARGAMES.md](./overthewire/WARGAMES.md)

---

## 📝 Notlar

| Dosya | Konu |
|---|---|
| [binexp_yol_haritasi.md](./notes/binexp_yol_haritasi.md) | Binary exploitation yol haritası |
| [x86_binexp_birlestirme.md](./notes/x86_binexp_birlestirme.md) | x86 kursu ile Binary Exploitation serisini birleştirme planı |
