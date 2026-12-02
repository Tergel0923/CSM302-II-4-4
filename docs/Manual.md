# ГАРЫН АВЛАГА — Kernel Data Structures

**Баг:** II-4-4 · **Сэдэв:** Kernel Data Structures · **Багш:** Г. Ганбат /F.CS10/
**Огноо:** 2026-11-23 · **Хувилбар:** `v2.0-final`
**Repository:** https://github.com/Tergel0923/CSM302-II-4-4

## 1. Manual

### 1.1 Хэрэглэгчийн заавар

#### 1.1.1 Програмын зорилго

Програм нь Linux kernel-ийн linked list-ийг граф хэлбэрээр харуулна. Part I-д 4 RGB өнгөтэй, циклийн хоёр чиглэлтэй жагсаалт, Part II-д Collatz дараалал байна. Элемент нэмэх, устгах, хайх, reset хийхэд next/prev холбоос хэрхэн өөрчлөгдөхийг граф ба хүснэгтээс харна.

#### 1.1.2 Дэмжих орчин

- Practice (demo) горим: Windows, Linux, macOS; Python 3.10+; Chrome, Brave эсвэл Firefox. Kernel шаардахгүй.
- Live горим: Ubuntu 22.04 эсвэл 24.04 VM, kernel 5.6+, ажиллаж буй kernel-тэй яг таарах headers.

Practice горимд амжилттай ажилласан нь kernel module ажилласны нотолгоо биш. UI-ийн баруун дээд буланд горимын badge байнга харагдана.

#### 1.1.3 Суулгах эсвэл нээх алхам

Нэмэлт сан суулгахгүй. Repository-г татаад demo горимоор ажиллуулна.

```
git clone https://github.com/Tergel0923/CSM302-II-4-4.git
cd CSM302-II-4-4
python3 src/ui/server.py --mode demo
```

Windows дээр `py src\ui\server.py --mode demo` (эсвэл `python`). Дараа нь browser дээр http://127.0.0.1:8765 хаягийг нээнэ. Зогсоохдоо terminal дээр Ctrl+C дарна. Порт завгүй бол `--port 8766` нэмнэ.

#### 1.1.4 Оролт ба тохиргоо

Зүүн талын «Туршилтын удирдлага» хэсэгт «Бүтэц»-ээс Part I эсвэл Part II-г сонгоно.

- Part I: R, G, B (0–255 бүхэл тоо) ба устгах элементийн дугаар.
- Part II: Коллатцын эхлэх утга (эерэг бүхэл тоо).
- Part II сонгосон үед Part I-ийн товчнууд харагдахгүй, зөвхөн Collatz-ийн удирдлага харагдана.
- «Жишээ туршилтууд»: Улаан, RGB 10,20,30, Цэнхэр ногоон, Коллатц 1 / 15 / 27. Эдгээр товч оролтыг бөглөнө, үйлдэл хийхгүй. Үйлдлийг Нэмэх, Хайх эсвэл Дадлагын дараалал үүсгэх товчоор хийнэ.
- Граф дээрх элементийг дарахад түүний RGB ба дугаар оролтод орно.

![Зураг 1. Part I: анхны 4 элемент (practice горим).](screenshots/final-1-part1-initial.png)

#### 1.1.5 Ажиллуулах, зогсоох, reset хийх

- Нэмэх, RGB утгаар хайх, Устгах, Дадлагын дараалал үүсгэх товчоор үйлдэл хийнэ.
- «Анхны 4 элементийг сэргээх» нь reset хийж ID 1–4 болгоно. «Хоослох» нь жагсаалтыг хоосолж, HEAD өөрийгөө заана.
- «Одоогийн төлөвийг шинэчлэх» нь шинэ snapshot уншина. «2 секунд тутам төлөв шинэчлэх»-ийг тэмдэглэвэл автоматаар уншина.
- «JSON файл татах» нь одоогийн төлөв ба үйлдлийн түүхийг хадгална.
- Зогсоохдоо terminal дээр Ctrl+C дарна. Энэ нь kernel module-ийг unload хийхгүй (1.2.4-ийг үз).

#### 1.1.6 Дүрслэлийн тэмдэг, өнгө, төлөв

- HEAD (дугаар 0): sentinel, өгөгдлийн элемент биш.
- Ногоон сум: next холбоос. Цэнхэр сум: prev холбоос.
- Шар хүрээ: RGB хайлтын эхний тохирсон элемент.
- Өнгөт жижиг дөрвөлжин: элементийн RGB өнгө.
- «Элемент №N»: logical ID. Энэ нь kernel-ийн хаяг биш, холбоосоос гаргасан дугаар.
- Граф мөр бүрт хамгийн ихдээ 4 элемент байрлана, дараагийн мөр эсрэг чиглэлтэй (могой хэлбэр). Урт жагсаалт графын дотор гүйлгэгдэнэ. Нарийн дэлгэц дээр баганын тоо багасна.

![Зураг 2. Part II: Collatz start=27, 112 элемент. Зөвхөн Collatz-ийн удирдлага харагдана.](screenshots/final-4-part2-collatz27.png)

#### 1.1.7 Хоёроос доошгүй жишээ

**Жишээ 1: нэмэх, хайх, устгах**

1. «Анхны 4 элементийг сэргээх»: count=4, HEAD.next=1, HEAD.prev=4.
2. R=10, G=20, B=30 оруулаад «Нэмэх»: count=5, шинэ ID=5.
3. «RGB утгаар хайх»: олдсон дугаар 5, элемент шар хүрээтэй болно.
4. Устгах дугаарт 5 оруулаад «Устгах»: count=4, 4-ийн next=0, HEAD.prev=4.
5. Дахин хайвал «Тохирох RGB утга олдсонгүй». «Хоослох» дарвал HEAD-ийн хоёр холбоос 0 болно.

![Зураг 3. Жишээ 1: RGB 10,20,30 нэмээд хайсан байдал.](screenshots/final-2-part1-add-search.png)

**Жишээ 2: Collatz (start=15)**

Demo горимд Part II сонгож, эхлэх утгад 15 бичээд «Дадлагын дараалал үүсгэх» дарна. 18 элемент гарч, эхний утга 15, сүүлийн утга 1 байна: 15, 46, 23, 70, 35, 106, 53, 160, 80, 40, 20, 10, 5, 16, 8, 4, 2, 1.

Live горимд дарааллыг UI-аас биш, terminal-аас солино:

```
sudo rmmod collatz
sudo insmod src/kernel/collatz.ko start=15
```

Дараа нь UI дээр «Одоогийн төлөвийг шинэчлэх» дарна. Хэрэв өмнө module ачаалаагүй бол `rmmod`-ыг алгасна.

![Зураг 4. Жишээ 2: Collatz start=15, 18 элемент.](screenshots/final-3-part2-collatz15.png)

**Жишээ 3: захын утга**

start=1 бол 1 элемент, start=25 бол 24, start=27 бол 112 элемент гарна. start=0 болон 2^64−1 (ULL_MAX) татгалзагдана. Буруу start-тай live ачаалалт амжилтгүй болно, дараа нь зөв start-аар дахин `insmod` хийнэ.

#### 1.1.8 Түгээмэл алдаа ба шийдэл

- «Утга 0–255 завсарт байх ёстой»: R, G, B нь 0–255 бүхэл тоо байх ёстой. Хоосон, бутархай, тэмдэгт болохгүй.
- «Ийм дугаартай элемент олдсонгүй»: Төлөвийн хүснэгтээс зөв дугаарыг шалгана.
- «Жагсаалт 128 элементийн хязгаарт хүрсэн»: Устгах эсвэл «Хоослох» дарна.
- «Хүсэлт зөвшөөрөгдсөнгүй» (403): сервер дахин асаасан бол хуучин хуудасны token хүчингүй болно. Хуудсыг дахин ачаална (Ctrl+R).
- Live горимд «Коллатц 1/15/27» дарсан ч дараалал солигдохгүй: Энэ нь хэвийн. Live горимд дарааллыг module тодорхойлдог. UI «Ачаалсан дараалал: start=…» гэж харуулж, шинэ утгад хэрэгтэй `insmod` командыг гаргана. Командыг ажиллуулаад «Шинэчлэх» дарна.
- «Address already in use»: `--port 8766` гэж өөр порт өгч, шинэ хаягийг нээнэ.
- «Invalid Host» / 403: `localhost` биш `127.0.0.1` хаягаар нээнэ.
- `/lib/modules/.../build` байхгүй: ажиллаж буй kernel-тэй таарах headers суулгана.
- «Invalid module format»: өөр kernel дээр build хийсэн. Headers-тэй дахин build хийнэ.
- «Key was rejected»: VM-ийн Secure Boot, module signing тохиргоог шалгана.
- «Operation not permitted»: `sudo` ашиглаагүй эсвэл VM/container module ачаалахыг хориглосон.
- `/proc/kds_colors` байхгүй: `colors.ko` ачаалаагүй. `insmod`, `dmesg`-ийг шалгана.
- File exists (`insmod` үед): module ачаалагдсан байна, эхлээд `rmmod` хийнэ.

![Зураг 5. Сервер дахин асаасны дараа гарсан 403 мэдээлэл.](screenshots/final-7-error-403-hint.png)

### 1.2 Operational заавар

#### 1.2.1 Repository clone хийх

```
git clone https://github.com/Tergel0923/CSM302-II-4-4.git
cd CSM302-II-4-4
```

Бодит kernel module зөвхөн Ubuntu 22.04/24.04 VM дээр ажиллана. Windows дээр kernel module ачаалагдахгүй. WSL2 дээр өөр kernel, headers хэрэгтэй тул VM ашиглах нь хялбар.

#### 1.2.2 OS, compiler/runtime, version

GCC, Make, Python 3.10+ ба ажиллаж буй kernel-тэй яг таарах headers хэрэгтэй.

```
sudo apt update
sudo apt install build-essential linux-headers-$(uname -r) python3 git
uname -r
gcc --version
python3 --version
```

#### 1.2.3 Dependency суулгах

UI нь зөвхөн Python-ийн стандарт сан ашиглана. Нэмэлт зүйл:

- PDF дахин гаргахад `reportlab` (`pip install reportlab`).
- Browser дээрх layout тестэд Node.js ба `playwright-core` (`npm i playwright-core`).

#### 1.2.4 Build ба Run команд

```
make kernel
sudo insmod src/kernel/colors.ko
sudo insmod src/kernel/collatz.ko start=15
sudo python3 src/ui/server.py --mode kernel
```

Browser дээр http://127.0.0.1:8765 нээнэ. Browser-ийг root эрхээр ажиллуулахгүй. Server нь root-only `/proc` файлд хандахын тулд `sudo`-оор ажиллана. Энэ нь тусгаарласан сургалтын VM-д зориулсан.

Terminal-аас шалгах:

```
sudo cat /proc/kds_colors
sudo cat /proc/kds_collatz
printf 'ADD 10 20 30\n' | sudo tee /proc/kds_colors
sudo dmesg | grep -E 'kds_colors|kds_collatz'
```

Зогсоох: эхлээд UI-ийн серверийг Ctrl+C-ээр зогсооно. Дараа нь:

```
sudo rmmod collatz
sudo rmmod colors
sudo dmesg | grep -E 'kds_colors|kds_collatz'
```

Log-д `removed N nodes; list empty=1` гарна, `/proc/kds_colors` ба `/proc/kds_collatz` арилна.

#### 1.2.5 Үндсэн тестийн өгөгдөл

Үндсэн тестийн өгөгдөл (практик горим ба live горимд адил):

| № | Үйлдэл | Хүлээгдсэн үр дүн |
|---|---|---|
| A1 | RESET | count=4, HEAD.next=1, HEAD.prev=4 |
| A2 | ADD 10 20 30 | count=5, шинэ ID=5, HEAD.prev=5 |
| A3 | SEARCH 10 20 30 | found=5 |
| A4 | DELETE 5 | count=4, HEAD.prev=4, 4-ийн next=0 |
| A5 | SEARCH 10 20 30 | found=0 |
| A6 | CLEAR | HEAD.next=0, HEAD.prev=0 |
| A7–A10 | Collatz start=1 / 15 / 25 / 27 | 1 / 18 / 24 / 112 элемент, сүүлийн утга 1 |

Автомат тест:

```
make test
make test-ui
CHROME_PATH=/usr/bin/chromium make test-browser
```

- `make test`: 27 Python тест (оролтын шалгалт, модель, Collatz, HTTP token/origin, шүүмжлэгчийн A1–A10) ба C тест (shared arithmetic header-ийг GCC + ASan/UBSan-аар шалгана). LeakSanitizer ажиллахгүй container-д `ASAN_OPTIONS=detect_leaks=0 make test` ажиллуулна.
- `make test-ui`: Node.js хэрэгтэй. UI-ийн логикийг шалгана (удирдлага солигдох, preset, 403 санамж, live горимын Collatz товч).
- `make test-browser`: бодит Chromium дээр layout шалгана (`npm i playwright-core` хийсэн байх).

Windows дээр `make` байхгүй бол: `python -m unittest discover -s tests -p "test_*.py"`.

#### 1.2.6 Нэмэлт boundary/error test

- Буруу RGB: -1, 256, текст, хоосон, 1.5. Хариу нь HTTP 400, жагсаалт өөрчлөгдөхгүй.
- 129 дэх элемент нэмэх: HTTP 400.
- Collatz start=0 ба 2^64−1: татгалзана.
- Буруу token эсвэл Origin-гүй хүсэлт: HTTP 403.
- Бодит kernel дээр (module ачаалаагүй үед):

```
make kernel
sudo python3 tests/kernel_acceptance.py | tee docs/evidence/kernel-acceptance.txt
```

Төгсгөлд `ALL KERNEL ACCEPTANCE CHECKS PASSED` гарах ёстой. Script нь өмнө ачаалсан module байвал state-ийг устгахгүй зогсоно.

#### 1.2.7 Хүлээгдсэн үр дүн

Live горимд шалгах зүйлс:

- UI-ийн badge «БОДИТ LINUX ЦӨМ» гэж харагдана, анхны 4 өнгө гарна.
- ADD, SEARCH дараа ID 5 ба холбоосууд зөв байна.
- CLEAR дараа HEAD өөрийгөө заана.
- Collatz start=15 үед 18 элемент, inspector-т сүүлийн утга 1.
- `dmesg`-д load үеийн traversal ба unload үеийн cleanup гарна.

Нотолгоог нэг командаар цуглуулж болно (Ubuntu VM, repository root):

```
make evidence
```

Энэ нь build, insmod, `/proc`, dmesg, rmmod, acceptance тестийг хийж `docs/evidence/live/` хавтаст хадгална. Practice горимын screenshot-ыг live гэж нэрлэхгүй.

#### 1.2.8 Known issues

- Бодит kernel дээр load/unload (insmod/rmmod), dmesg, live screenshot-ийн нотолгоо repository-д хараахан оруулаагүй. Ubuntu VM дээр `make evidence` ажиллуулна.
- Ubuntu 6.8.0-138 headers дээр хоёр module compile/link хийгдсэн (W=1).
- Module дахин ачаалахад state шинээр үүснэ. Persistent database байхгүй.
- Өөр terminal эсвэл өөр tab-аас өөрчилсөн бол «Шинэчлэх» дарж төлөвийг уншина.
- Үйлдлийн түүх зөвхөн тухайн tab-ийн амжилттай командыг хадгална. Page reload хийвэл арилна, тиймээс өмнө нь JSON-оор татна.
- Layout-ийг headless Chromium (Linux) дээр шалгасан. Windows дээр Brave-ээр гараар нээж үзсэн.
- Local server-ийг internet-д нээхээр зохиогоогүй.
