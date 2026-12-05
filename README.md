<div align="center">
  <img height="300" width="600" src="https://user-images.githubusercontent.com/74038190/225813708-98b745f2-7d22-48cf-9150-083f1b00d6c9.gif"  />
</div>

---

## 👋 Сафаров Нурлан — Golang-разработчик

---

### ОБО МНЕ: 

* **Специализация:** проектирую и разрабатываю отказоустойчивые микросервисы на **Go** (в том числе и асинхронную обработку данных)
* **Системный бэкграунд:** раньше писал на **C и C++** (сборщик мусора, стековая виртуальная машина), благодаря чему хорошо понимаю работу памяти, многопоточность и внутреннее устройство систем.
* **Алгоритмы:** в апреле 2026 года вошёл в топ лучших участников **«Тренировок по алгоритмам» от Яндекса**
* **Подход к работе:** пишу чистый, тестируемый код, ценю конструктивное код-ревью и аргументированное обсуждение архитектуры
* **Образование:** магистратура ННГУ им. Н. И. Лобачевского — **«Программная инженерия»** (2025–2027 гг.). Бакалавриат с отличием — **«Фундаментальная информатика и информационные технологии»** (2021–2025 гг.)
* **Вне кода:** теоретическая физика (космология), спортивный бадминтон, этичный хакинг и высшая математика
---

### ИНТЕРЕСНЫЕ ПРОЕКТЫ


<div align="center">
<img src="https://user-images.githubusercontent.com/55389276/140866485-8fb1c876-9a8f-4d6a-98dc-08c4981eaf70.gif" width="300" height="200" />
</div>

| Проект | Стек и ключевые решения |
| :--- | :--- |
| **[URL Shortener](https://github.com/safarov-nm/go-url-shortener)** | **Go, Chi, Redis, PostgreSQL (`pgxpool`), Docker**<br>Сервис сокращения ссылок с криптостойкой генерацией кодов (`crypto/rand`), защитой от коллизий, кэшированием Cache-Aside в Redis (TTL 24 ч.) и асинхронным сбором статистики переходов в отдельной горутине без замедления ответа. Реализованы `slog`, Graceful Shutdown и юнит-тесты с моками |
| **[Hybrid Task Tracker](https://github.com/safarov-nm/go-task-tracker)** | **Go, gRPC, Protobuf, REST API, PostgreSQL**<br>Сервис управления задачами с одновременной работой REST HTTP/JSON и gRPC (HTTP/2) транспортов поверх единого сервисного слоя. Спроектирован контракт в Protobuf, написан консольный gRPC-клиент, настроен маппинг ошибок в gRPC-статусы и одновременный Graceful Shutdown серверов |
| **[Async Notification Service](https://github.com/safarov-nm/go-notification-service)** | **Go, PostgreSQL, Concurrency (`Worker Pool`)**<br>Сервис фоновых уведомлений с ограниченным пулом воркеров на буферизированных каналах и `sync.WaitGroup`. Реализован механизм **Crash Recovery** (восстановление зависших задач из БД при рестарте), политика Retry с экспоненциальной задержкой и идемпотентность через `Idempotency-Key` |
| **Сборщик мусора на C++** | **C++, Управление памятью**<br>*(Под менторством экс-инженера Intel)* Реализован алгоритм Mark-and-Sweep, выделение памяти по стратегии First-Fit, обход графа объектов от корневых указателей и корректная обработка циклических ссылок (покрыто тестами на деревьях и графах). |
| **Виртуальная машина на C** | **C, Низкоуровневая архитектура**<br>*(Под менторством экс-инженера Intel)* Стековая виртуальная машина и интерпретатор с поддержкой арифметических/логических операций, стековых инструкций (`PUSH`, `POP`, `DUP`, `SWAP`) и условных переходов |
---

### РАСШИРЕННАЯ СТАТИСТИКА GITHUB

<div align="center">
  <table>
    <tr>
      <td align="left" width="50%">
        <img src="http://github-profile-summary-cards.vercel.app/api/cards/stats?username=safarov-nm&theme=swift" alt="Общая статистика" />
      </td>
    </tr>
    <tr>
      <td align="right" width="50%">
        <img src="http://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=safarov-nm&theme=swift&utcOffset=8" alt="Продуктивное время" />
      </td>
    </tr>
  </table>
</div>

---

### МОЙ СТЕК И ИНСТРУМЕНТЫ



<div align="center">

[![My Skills](https://skillicons.dev/icons?i=go,postgres,redis,kafka,github,docker,prometheus,powershell,postman,git,linux,python,c,cpp,vscode,windows&perline=9)](https://skillicons.dev)

</div>

---

### СПОСОБЫ СВЯЗИ СО МНОЙ

<p align="center">
<a href="https://t.me/donnt_panic" target="_blank"><img align="center" src="https://img.shields.io/badge/Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" height="30" /></a>
<a href="https://vk.com/safarov_nm" target="_blank"><img align="center" src="https://img.shields.io/badge/ВКонтакте-0077FF?style=for-the-badge&logo=vk&logoColor=white" height="30" /></a>
<a href="https://leetcode.com/safarov-nm" target="_blank"><img align="center" src="https://img.shields.io/badge/-LeetCode-FFA116?style=for-the-badge&logo=LeetCode&logoColor=black" height="30" /></a>
<a href="mailto:safarov_nm@mail.ru" target="_blank"><img align="center" src="https://img.shields.io/badge/Почта@mail.ru-005FF9?style=for-the-badge&logo=mail.ru&logoColor=white" height="30" /></a>
</p>

---

### ССЫЛКА НА РЕЗЮМЕ

<p align="center">
<a href="https://cloud.mail.ru/public/PUiL/Wwe47Nfxw" target="_blank">
  <img src="https://img.shields.io/badge/-📄_Резюме-2D3748?style=for-the-badge&logo=googledrive&logoColor=white" alt="Резюме" />
</a>
</p>

---

### СТАТИСТИКА АКТИВНОСТИ

![snake gif](https://raw.githubusercontent.com/safarov-nm/safarov-nm/output/github-snake.svg)
