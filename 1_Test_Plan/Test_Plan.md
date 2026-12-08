# 📋 Test Plan — SauceDemo E-Commerce Application

## 1. Giriş (Introduction)
Bu sənəd **SauceDemo** (`https://www.saucedemo.com`) veb tətbiqinin funksional test prosesini planlaşdırmaq və idarə etmək məqsədilə hazırlanmışdır.

## 2. Testin Əhatə Dairəsi (Scope)
### Test ediləcək modullar (In-Scope):
* **Autentifikasiya (Login/Logout):** Müxtəlif istifadəçi rolları ilə (`standard_user`, `locked_out_user`, `problem_user`) giriş və çıxış.
* **Məhsul Kataloqu (Inventory):** Məhsulların siyahılanması, qiymət və ada görə filtrləmə (A-Z, Z-A, Low-High, High-Low).
* **Alış-veriş Səbəti (Cart):** Məhsulun səbətə əlavə edilməsi, sayının yoxlanılması və səbətdən silinməsi.
* **Sifarişin Rəsmiləşdirilməsi (Checkout):** Müştəri məlumatlarının daxil edilməsi, yekun qiymət hesablanması (vergi daxil) və sifarişin tamamlanması.

### Test edilməyəcək hissələr (Out-of-Scope):
* Ödəniş şlüzlərinin (Payment Gateway) real bank kartları ilə inteqrasiyası (tədris mühiti olduğu üçün mövcud deyil).
* Performans və yük testləri (Load/Stress Testing).

## 3. Test Mühiti (Test Environment)
* **Əməliyyat Sistemi:** Windows 11
* **Brauzer:** Google Chrome (Son versiya)
* **Alətlər:** Chrome DevTools, Postman, GitHub

## 4. Giriş və Çıxış Meyarları (Entry & Exit Criteria)
* **Entry Criteria:** Test mühitinin aktiv olması, test istifadəçi hesablarının mövcudluğu.
* **Exit Criteria:** Bütün planlaşdırılmış test case-lərin 100% icra olunması, kritik (Critical/High) xətaların sənədləşdirilməsi.
