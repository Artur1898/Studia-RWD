# ZASADY_PROJEKTU.md — HALA 09 Detailing

## 1. Tożsamość projektu
- **Marka:** HALA 09 — Studio Detailingu & Sklep z Kosmetykami
- **Charakter:** Fikcyjna firma usługowo-handlowa (studio detailingu + sklep e-commerce + blog poradnikowy)
- **Repozytorium:** https://github.com/Artur1898/Studia-RWD
- **GitHub Pages:** https://artur1898.github.io/Studia-RWD/
- **Miasto (dane przykładowe):** ul. Przemysłowa 44, 30-701 Kraków
- **Kontakt (dane przykładowe):** tel. +48 12 000 09 44, e-mail: kontakt@hala09.pl
- **Język serwisu:** wyłącznie polski (zero lorem ipsum, zero angielskich resztek szablonów)
- **Autor:** Artur Garczyk (zespół 1-osobowy)

## 2. Stałe decyzje wizualne (z Karty projektu)
- **Kolor wiodący (tło):** `#121417` (`--color-bg`)
- **Kolor pomocniczy (karty/sekcje):** `#1E2228` (`--color-surface`)
- **Kolor przycisku akcji (CTA):** `#F59E0B` (`--color-accent`), stan `:hover` `#D97706` (`--color-accent-hover`), tekst na przycisku zawsze `#121417`
- **Kolor tekstu:** `#E8EAED` (`--color-text`), tekst wtórny `rgba(232, 234, 237, 0.78)` (`--color-text-muted`)
- **Krój nagłówków:** `Barlow Condensed` (Google Fonts, 600, 700)
- **Krój tekstu:** `Inter` (Google Fonts, 400, 500, 600, 700)
- **Klimat:** ciemny, industrialny, techniczny — ostre narożniki (2 px), cienkie krawędzie, zero neonów i krzykliwych gradientów

## 3. Reguły techniczne (NIENARUSZALNE)
1. **Stack:** czysty HTML5, CSS3 i **Bootstrap 5.3.9 z CDN (jsDelivr)** wraz z `integrity` i `crossorigin="anonymous"`. ZAKAZ używania Tailwind CSS, Bulmy, Foundation, Sass czy bundlowania bez zgody.
2. **Jeden plik CSS:** wyłącznie `style.css` w katalogu głównym. ZAKAZ tworzenia dodatkowych plików `.css`, ZAKAZ bloków `<style>` w HTML, ZAKAZ stylów inline `style="..."`.
3. **Zmienne `:root`:** wszystkie kolory i fonty używane wyłącznie przez zmienne z `:root` z `style.css`. Na znaczniku `<html>` ustawiamy `lang="pl" data-bs-theme="dark"`.
4. **Siatka Bootstrapa:** każda sekcja oparta na `container` -> `row` -> `col-*`.
5. **Komponenty Bootstrapa:** korzystamy z natywnych komponentów (`.navbar`, `.card`, `.btn`, `.badge`, `.breadcrumb`, `.pagination`, `.form-control`, `.table`) ostylowanych w `style.css` — nie przepisujemy ich od zera.
6. **Menu i stopka:** identyczna zawartość, kolejność i adresy linków na wszystkich 11 stronach (blok między `<!-- HEADER_START -->` / `<!-- HEADER_END -->` oraz `<!-- FOOTER_START -->` / `<!-- FOOTER_END -->`). Jedyna dopuszczalna różnica na podstronie to przeniesienie klasy `active` i `aria-current="page"` na aktualny link w nawigacji.
7. **Semantyka i dostępność:** dokładnie jeden `<h1>` na stronę; obowiązkowe `<header>`, `<nav>`, `<main>`, `<footer>`; każdy `<img>` ma opisowy atrybut `alt`; brak `href="#"` oraz pustych linków; obszar dotyku min. `44 × 44 px` przy `360 px`; kontrast tekstu min. WCAG AA (`4,5:1`).
8. **Brak scrolla poziomego i nakładania:** test przy `360 px`, `768 px` i `1280 px`.
9. **SEO / Dane strukturalne:** każda strona ma unikalny `<title>`, `<meta name="description">`, komplet `og:title`, `og:description`, `og:image` oraz poprawny blok `<script type="application/ld+json">` zgodny z tabelą w zadaniu:
   - `index.html`: `LocalBusiness`
   - `single.html`: `BlogPosting`
   - `produkt.html`: `Product`
   - pozostałe strony: `LocalBusiness`
10. **Nazwy plików (stałe):**
    `index.html`, `blog.html`, `single.html`, `sklep.html`, `produkt.html`, `koszyk.html`, `zamowienie.html`, `konto.html`, `kontakt.html`, `polityka-prywatnosci.html`, `404.html`.

## 4. Zakaz dla AI
NIE zmieniaj palety HEX ani Google Fonts. NIE dopisuj własnych plików CSS ani JS frameworków. NIE zmieniaj nazw plików. NIE usuwaj ani nie przestawiaj pozycji w `<header>` i `<footer>`. NIE używaj `href="#"` jako zaślepek.
