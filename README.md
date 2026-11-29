# nts-site — сайт Neman Technical Solutions

Статический сайт, две языковые версии (RU — без суффикса, EN — `-en`). Собирается скриптом `fab/06-site-mockup/build_site.py --prod` из текстов NTS-FAB-SCI-02 (статьи) и словарей RU/EN внутри скрипта (главная). HTML здесь руками не правится.

## Публикация на GitHub Pages
1. Создать репозиторий `neman-technical-solutions/nts-site`, положить содержимое этой папки в ветку `main`.
2. Создать `.github/workflows/pages.yml` из файла `pages.yml.txt` (папка `.github` не записывается удалёнными средствами, поэтому файл лежит рядом): `mkdir .github\workflows; move pages.yml.txt .github\workflows\pages.yml`. Settings → Pages → Source: **GitHub Actions** — сайт выкладывается при каждом push.
3. Свой домен: Settings → Pages → Custom domain; у регистратора — CNAME на `<org>.github.io`. После этого вписать адрес в `SITE_URL` скрипта сборки и пересобрать — появятся canonical, hreflang и `sitemap.xml`.

Любой другой статический хостинг (Netlify, Cloudflare Pages, nginx) — выложить папку как есть.

## Перед первой публикацией — заполнить
- `SITE_URL` и `CONTACT_EMAIL` в `build_site.py` (сейчас пусто: форма и кнопка «Написать» без адреса ведут друг на друга).
- Показатели полигонов (блок «Опыт внедрения») — после предпроектных обследований.
- Профили экспертов (сейчас один).
- Части I, II, IV белой книги помечены «Готовится».

## Состав
`index[-en].html`, `nauchnaya-osnova[-en].html`, `k1…k12[-en].html`, `404.html`, `tokens.css` (NTS-DS-01), `site.css`, `fonts.css` + `fonts/` (Manrope, Playfair Display — OFL, кириллица и латиница), `favicon.svg`, `robots.txt`, `.nojekyll`.
