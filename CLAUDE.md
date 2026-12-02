# Личный сайт Бахыт Курмановой

Живой сайт: https://bakhytkurmanova.pages.dev

## Деплой
- Cloudflare Pages (проект `bakhytkurmanova`) подключён к этому репо: каждый push в `main` сам выкладывается на сайт за ~1 минуту. Ничего больше делать не нужно — ни Chrome, ни zip, ни токенов.
- Коммит: `git -c user.name="sinfl0wr" -c user.email="sinfl0wr@users.noreply.github.com" commit ...` (с личной почтой коммит блокируется).
- После push проверить: `curl -s https://bakhytkurmanova.pages.dev/?v=$RANDOM | grep "<новая строка>"`.

## Правила контента
- На сайте ТОЛЬКО «Курманова», никакого «Амангельды» (кроме неизменяемой ссылки на её Instagram https://www.instagram.com/bakhyt.khanum/ в href).
- Это ЛИЧНЫЙ сайт Бахыт Курмановой. Фамилия — Курманова (не Амангельды; «Бахыт Курмановой» в родительном). Центр MY SOUL закрыт — никакого MY SOUL, ТОО и адреса центра.
- Контакты: WhatsApp +7 775 160 06 36, Instagram https://www.instagram.com/bakhyt.khanum/, Telegram-канал https://t.me/+zn1WpLgFfaY3YTNi, почта kurmanovabahit@mail.ru.
- Цены и программы курсов — в index.html (объект `P` в скрипте — программы курсов).

## Код
- Один `index.html` + `vendor/` (GSAP, ScrollTrigger, Lenis) + `assets/`. Техника и мобильные приёмы — как у MyTeam (sinfl0wr/myteam-site).
- Проверять мобилку: playwright + /usr/bin/google-chrome, эмуляция iPhone 13, локальный http.server. Егор смотрит в Chrome на айфоне и на маке.

## Обязательно перед правками
- Прочитать документ проекта claude/mobile-sites-playbook.md — правила плавности на телефоне, особенности айфона и правки Егора по вёрстке. Новые находки дописывать туда же.
