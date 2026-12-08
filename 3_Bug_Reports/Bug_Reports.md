# 🐞 Bug Reports — SauceDemo

---

### BUG-001: `problem_user` ilə daxil olduqda bütün məhsulların şəkli eyni (it şəkli) görünür
* **Əlaqəli Test Case:** TC-008
* **Modul:** Inventory (Məhsul Kataloqu)
* **Severity (Ciddilik):** Major (Böyük)
* **Priority (Vaciblik):** High (Yüksək)
* **Status:** Open
* **Mühit:** Windows 11, Google Chrome

**Təsvir (Description):**  
`problem_user` hesabı ilə sistemə daxil olduqda bütün məhsul kartlarında məhsulun öz şəkli əvəzinə səhv olaraq eyni şəkil (`sl-404.jpg` - it şəkli) əks olunur.

**Təkrarlama Addımları (Steps to Reproduce):**
1. `https://www.saucedemo.com` səhifəsinə daxil ol.
2. İstifadəçi adı yerinə `problem_user`, şifrə yerinə `secret_sauce` daxil et.
3. **Login** düyməsinə bas.
4. Məhsul kataloqundakı şəkilləri nəzərdən keçir.

**Gözlənilən Nəticə (Expected Result):**  
Hər bir məhsulun öz adına və təsvirinə uyğun unikal şəkli görünməlidir.

**Faktiki Nəticə (Actual Result):**  
Bütün 6 məhsulun hamısında eyni səhv şəkil görünür.

---

### BUG-002: Məhsullar səhifəsində səbətə əlavə edilmiş məhsulu "Remove" düyməsi ilə silmək olmur
* **Əlaqəli Test Case:** TC-009
* **Modul:** Shopping Cart (Səbət)
* **Severity (Ciddilik):** Critical (Kritik)
* **Priority (Vaciblik):** High (Yüksək)
* **Status:** Open
* **Mühit:** Windows 11, Google Chrome

**Təsvir (Description):**  
`problem_user` hesabı ilə hər hansı məhsulu səbətə əlavə etdikdən sonra əsas səhifədə aktivləşən **Remove** düyməsinə basdıqda məhsul səbətdən silinmir və düymə deaktiv olmur.

**Təkrarlama Addımları (Steps to Reproduce):**
1. `problem_user` / `secret_sauce` məlumatları ilə sistemə daxil ol.
2. İstənilən məhsulun altındakı **Add to cart** düyməsinə bas (səbət sayğacı `1` olur).
3. Eyni məhsulun altındakı qırmızı **Remove** düyməsinə bas.

**Gözlənilən Nəticə (Expected Result):**  
Məhsul səbətdən silinməli, düymə yenidən **Add to cart** olmalı və səbət sayğacı sıfırlanmalıdır.

**Faktiki Nəticə (Actual Result):**  
**Remove** düyməsi kliklənməyə reaksiya vermir, məhsul səbətdə qalır.

---

### BUG-003: Checkout səhifəsində "Last Name" xanasına məlumat daxil etmək mümkün deyil
* **Modul:** Checkout (Sifarişin Rəsmiləşdirilməsi)
* **Severity (Ciddilik):** Blocker (Bloklayıcı)
* **Priority (Vaciblik):** High (Yüksək)
* **Status:** Open
* **Mühit:** Windows 11, Google Chrome

**Təsvir (Description):**  
`problem_user` hesabı ilə sifarişi rəsmiləşdirərkən (Checkout: Your Information mərhələsində) **Last Name** (Soyad) xanasına klaviaturadan simvol daxil etdikdə mətn **First Name** xanasına yazılır və ya soyad xanası boş qalır, nəticədə sifarişi tamamlamaq mümkün olmur.

**Təkrarlama Addımları (Steps to Reproduce):**
1. `problem_user` hesabı ilə sistemə daxil ol və səbətə 1 məhsul əlavə et.
2. Sağ yuxarıdakı səbət ikonuna, daha sonra **Checkout** düyməsinə bas.
3. **First Name** xanasına `Nurlan` yaz.
4. **Last Name** xanasına kliklə və `Huseynli` yazmağa çalış.
5. **Postal Code** xanasına `AZ1000` yaz və **Continue** düyməsinə bas.

**Gözlənilən Nəticə (Expected Result):**  
Soyad öz xanasına yazılmalı və **Continue** düyməsinə basdıqda növbəti mərhələyə keçid olmalıdır.

**Faktiki Nəticə (Actual Result):**  
**Last Name** xanası boş qalır və sistem *"Error: Last Name is required"* xətası verərək alış-verişi bloklayır.
