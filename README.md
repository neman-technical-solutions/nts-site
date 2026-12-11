# nts-site — сайт Neman Technical Solutions

Статический сайт, две языковые версии (RU — без суффикса, EN — `-en`). Собирается скриптом `fab/06-site-mockup/build_site.py --prod` из текстов NTS-FAB-SCI-02 (статьи) и словарей RU/EN внутри скрипта (главная). HTML здесь руками не правится.

## Публикация

GitHub Actions (`.github/workflows/pages.yml`) публикует корень репозитория на GitHub Pages при каждом слиянии в `main`. Адрес — https://neman-technical-solutions.github.io/nts-site/.

1. Измени тексты или скрипт сборки в репозитории `fab`.
2. Запусти `python build_site.py --prod` в `fab/06-site-mockup`.
3. Перенеси результат сборки в ветку этого репозитория.
4. Открой pull request в `main`.

Правила для агентов — `AGENTS.md`.

## Отложенные дефекты

| № | Дефект | Следствие | Срок |
|---|---|---|---|
| Д-01 | `SITE_URL` в `build_site.py` пуст | Нет canonical, hreflang и `sitemap.xml` | После выбора домена [ОТКРЫТО] |
| Д-02 | `FORM_ENDPOINT` в `build_site.py` пуст | Форма «Сертификат» работает в режиме `mailto:` | После запуска `cert_endpoint.py` на сервере [ОТКРЫТО] |

Пункты прежнего раздела «Перед первой публикацией» о блоке «Опыт внедрения» и частях белой книги «Готовится» сняты: на страницах сайта таких блоков нет на 11.12.2026 [Д].

## Состав
`index[-en].html`, `my2c-anketa.html`, `my2c-install.md`, `nauchnaya-osnova[-en].html`, `k1…k12[-en].html`, `404.html`, `tokens.css` (NTS-DS-01), `site.css`, `fonts.css` + `fonts/` (Manrope, Playfair Display — OFL, кириллица и латиница), `favicon.svg`, `robots.txt`, `.nojekyll`.
