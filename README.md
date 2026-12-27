<p align="center">
  <img src="logo.png" alt="STORM ADDRESSES" width="128" height="128"/>
</p>

<h1 align="center">STORM ADDRESSES</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Node.js-10b981?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Платформа Node.js"/>
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-JavaScript-f59e0b?style=for-the-badge&logo=javascript&logoColor=white" alt="Язык JavaScript"/>
  <img src="https://img.shields.io/badge/%D0%91%D1%8D%D0%BA%D0%B5%D0%BD%D0%B4-Express_%2B_Multer-3b82f6?style=for-the-badge&logo=express&logoColor=white" alt="Бэкенд Express + Multer"/>
  <img src="https://img.shields.io/badge/%D0%A1%D1%82%D0%B0%D0%BD%D0%B4%D0%B0%D1%80%D1%82-%D0%93%D0%90%D0%A0_%2F_%D0%A4%D0%98%D0%90%D0%A1_10_%D1%83%D1%80%D0%BE%D0%B2%D0%BD%D0%B5%D0%B9-8b5cf6?style=for-the-badge" alt="Стандарт ГАР / ФИАС 10 уровней"/>
  <img src="https://img.shields.io/badge/%D0%A2%D0%B0%D0%B1%D0%BB%D0%B8%D1%86%D1%8B-Excel_%2F_CSV_%2F_JSON-06b6d4?style=for-the-badge" alt="Таблицы Excel / CSV / JSON"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-HTML5_%2B_CSS-ec4899?style=for-the-badge&logo=html5&logoColor=white" alt="Интерфейс HTML5 + CSS"/>
</p>

## Описание

**STORM ADDRESSES** - высокоскоростной движок поиска, валидации, структурирования и 10-уровневой стандартизации адресов по стандартам ГАР и ФИАС в соответствии с правилами Минстроя и Постановлением № 1221. Серверное ядро на Node.js и Express в сочетании с интерактивным веб-интерфейсом позволяет мгновенно подбирать адреса с автодополнением, проверять реквизиты ЕГРЮЛ и БИК, выявлять дубликаты и выполнять массовую пакетную нормализацию таблиц с экспортом в форматы Excel, CSV и JSON.

## Происхождение и форки

Проект является оригинальной разработкой в рамках экосистемы STORM и создан с нуля для задач автоматизированного адресного разбора, нормализации и валидации данных. Логика 10-уровневой стандартизации по нормам ГАР / ФИАС (Постановление № 1221), HTTP-маршруты и веб-интерфейс реализованы без заимствования сторонних проприетарных движков.

## Описание технологического стека

- **Язык и среда выполнения**: JavaScript (Node.js) - серверное ядро (`src/server.js`), скрипт импорта (`scripts/import_gar.js`) и модульные тесты (`tests/test_standardizer.js`).
- **Серверный фреймворк**: Express и CORS - локальный HTTP-сервер и API поиска, автодополнения и стандартизации адресов.
- **Загрузка и парсинг таблиц**: Multer и SheetJS (`xlsx`) - потоковый прием загружаемых файлов, разбор и формирование таблиц Excel и CSV.
- **Клиентский интерфейс**: HTML5, CSS и JavaScript (`public/`) - веб-приложение для одиночной и пакетной обработки адресных списков.
- **Адресная модель**: 10-уровневая структура ГАР / ФИАС по требованиям Минстроя (Постановление № 1221) с поддержкой контекстов ЕГРЮЛ и БИК.

## Ключевые возможности

- **10-уровневая стандартизация ГАР**: разбор и нормализация произвольных адресных строк по полной иерархии Государственного адресного реестра и ФИАС согласно правилам Минстроя (Постановление № 1221).
- **Интеллектуальный поиск и автодополнение**: быстрый подбор адресных объектов с исправлением опечаток и мгновенными подсказками на лету через HTTP API.
- **Пакетная проверка таблиц**: загрузка массивов адресов через Multer и SheetJS (xlsx) для массовой валидации, структурирования и выявления дубликатов.
- **Поддержка справочников ЕГРЮЛ и БИК**: комплексная работа с адресными записями, кодами банков и регистрационными реквизитами организаций.
- **Автономный импорт базы ГАР**: встроенный скрипт scripts/import_gar.js для подготовки и индексации локального адресного хранилища.
- **Экспорт структурированных данных**: выгрузка нормализованных результатов и отчетов в форматы Excel (.xlsx), CSV и JSON.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 11, Windows 10, Linux (Ubuntu, Debian, Arch) и macOS - кроссплатформенная работа в среде Node.js.
- **Веб-окружение**: современные настольные и мобильные браузеры (Chromium, Firefox, Safari) для взаимодействия с веб-интерфейсом.
- **Данные и справочники**: локальный индекс ГАР / ФИАС, таблицы Excel (.xlsx), файлы CSV и JSON.

## Установка и запуск

- **Клонирование и установка зависимостей**: скопируйте репозиторий и установите пакеты проекта командой `npm install`.
- **Импорт справочника ГАР**: подготовьте локальную базу адресов с помощью команды `npm run import-gar` (`node scripts/import_gar.js`).
- **Запуск сервера и веб-интерфейса**: стартуйте приложение командой `npm start` (`node src/server.js`) и откройте локальный интерфейс в браузере.
- **Тестирование движка**: проверьте корректность алгоритмов стандартизации командой `npm test` (`node tests/test_standardizer.js`).
- **Готовые пакеты (при публикации в Releases)**: при наличии бинарных сборок скачайте `Setup.exe` или `Portable.zip` со страницы Releases, установите приложение либо распакуйте архив в рабочую папку.

## Благодарности

- **Технологии и библиотеки**: команды Node.js, Express, CORS, Multer и SheetJS (xlsx) - за надежный серверный стек, обработку загружаемых файлов и работу с таблицами.
- **Форматы и сервисы**: реестры ГАР и ФИАС, правила адресации Минстроя (Постановление № 1221) - за унифицированную модель адресной иерархии.
- **Программы и утилиты**: инструменты импорта данных и тестирования JavaScript - за стабильность разбора и проверки адресных строк.
- **Дизайн-система и экосистема**: экосистема STORM и сообщество тестировщиков - за единые стандарты качества и обратную связь.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Hochgeschwindigkeits-Engine fuer 10-stufige GAR/FIAS-Adressstandardisierung, Validierung und Stapelverarbeitung auf Node.js-Basis.**

- 10-stufige Adressstandardisierung nach GAR- und FIAS-Vorgaben gemaess Verordnung Nr. 1221.
- Schnelle Adresssuche mit Echtzeit-Autovervollstaendigung und Tippfehlerkorrektur.
- Stapelverarbeitung grosser Adresslisten ueber Express, Multer und SheetJS (xlsx) inklusive Duplikaterkennung.
- Unterstuetzung fuer EGRUL- und BIK-Verzeichnisabgleiche sowie strukturierte JSON- und CSV-Ausgabe.
- Lokaler GAR-Datenbankimport per CLI-Skript und interaktive Web-Oberflaeche auf Node.js-Basis.

Repository klonen, Abhaengigkeiten mit npm install installieren, GAR-Daten per npm run import-gar laden und mit npm start starten oder Setup.exe bzw. Portable.zip aus Releases nutzen.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**High-speed Node.js engine for 10-level GAR/FIAS address standardization, autocomplete, and batch spreadsheet validation.**

- 10-level GAR and FIAS address standardization compliant with Minstroy rules and Decree No. 1221.
- Real-time address search and autocomplete with typo tolerance over an Express HTTP API.
- Batch spreadsheet validation, deduplication, and normalization via Multer and SheetJS (xlsx).
- Integrated support for EGRUL and BIK reference contexts alongside structured address parsing.
- Offline GAR catalog indexing script and clean export to Excel, CSV, and JSON formats.

Clone the repository, run npm install, import the GAR dataset via npm run import-gar, and launch with npm start or grab Setup.exe / Portable.zip from Releases when published.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Motor de alto rendimiento en Node.js para busqueda, validacion y estandarizacion de direcciones GAR/FIAS en 10 niveles.**

- Estandarizacion de direcciones en 10 niveles GAR y FIAS segun las normas y el Decreto n. 1221.
- Busqueda rapida y autocompletado inteligente con correccion de errores tipograficos en tiempo real.
- Validacion y normalizacion por lotes de hojas Excel y CSV mediante Express, Multer y SheetJS (xlsx).
- Soporte integrado para referencias EGRUL y BIK junto con deteccion de registros duplicados.
- Importacion local del catalogo GAR por CLI y exportacion limpia a Excel, CSV y JSON.

Clona el repositorio, ejecuta npm install, importa la base con npm run import-gar e inicia el servidor con npm start, o descarga Setup.exe o Portable.zip desde Releases.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Moteur haute vitesse sous Node.js pour la recherche, la validation et la standardisation d'adresses GAR/FIAS sur 10 niveaux.**

- Standardisation d'adresses sur 10 niveaux GAR et FIAS conforme aux regles du decret n. 1221.
- Recherche rapide et saisie semi-automatique avec correction des fautes de frappe en temps reel.
- Traitement par lots de fichiers Excel et CSV via Express, Multer et SheetJS (xlsx) avec detection des doublons.
- Prise en charge des referentiels EGRUL et BIK en plus de l'analyse structuree des adresses.
- Script d'importation locale de la base GAR et exportation directe vers Excel, CSV et JSON.

Clonez le depot, executez npm install, importez la base via npm run import-gar et lancez le serveur avec npm start, ou utilisez Setup.exe ou Portable.zip depuis Releases.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Motore ad alta velocita in Node.js per ricerca, validazione e standardizzazione di indirizzi GAR/FIAS a 10 livelli.**

- Standardizzazione degli indirizzi su 10 livelli GAR e FIAS secondo le regole e il Decreto n. 1221.
- Ricerca istantanea e completamento automatico con tolleranza agli errori di battitura.
- Elaborazione batch di file Excel e CSV tramite Express, Multer e SheetJS (xlsx) con rilevamento duplicati.
- Supporto per i contesti di riferimento EGRUL e BIK insieme all'analisi strutturata degli indirizzi.
- Script CLI per l'importazione locale del catalogo GAR ed esportazione verso Excel, CSV e JSON.

Clona il repository, esegui npm install, importa i dati con npm run import-gar e avvia il server con npm start oppure scarica Setup.exe o Portable.zip da Releases.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Motor de alta velocidade em Node.js para busca, validacao e padronizacao de enderecos GAR/FIAS em 10 niveis.**

- Padronizacao de enderecos em 10 niveis GAR e FIAS conforme as regras e o Decreto n. 1221.
- Busca rapida e preenchimento automatico em tempo real com correcao de erros de digitacao.
- Validacao e normalizacao em lote de planilhas Excel e CSV via Express, Multer e SheetJS (xlsx).
- Suporte integrado a consultas de referencia EGRUL e BIK alem da deteccao de duplicatas.
- Script local de importacao da base GAR e exportacao estruturada para Excel, CSV e JSON.

Clone o repositorio, execute npm install, importe os dados com npm run import-gar e inicie com npm start, ou baixe Setup.exe ou Portable.zip em Releases.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Cong cu Node.js toc do cao de tim kiem, xac thuc va chuan hoa dia chi GAR/FIAS 10 cap kem xu ly bang tinh hang loat.**

- Chuan hoa dia chi 10 cap theo he thong GAR va FIAS tuan thu quy dinh Nghi dinh so 1221.
- Tim kiem dia chi toc do cao va tu dong hoan thanh theo thoi gian thuc voi kha nang sua loi chinh ta.
- Xac thuc va chuan hoa hang loat bang tinh Excel, CSV qua Express, Multer va SheetJS (xlsx).
- Ho tro tra cuu du lieu tham chieu EGRUL va BIK cung phat hien ban ghi trung lap.
- Cong cu nhap du lieu GAR cuc bo va xuat bao cao sach se sang Excel, CSV va JSON.

Sao chep kho luu tru, chay npm install, nhap du lieu bang npm run import-gar va khoi dong voi npm start hoac tai Setup.exe / Portable.zip tu Releases.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Хуткасны рухавік пошуку, валідацыі і 10-узроўневай стандартызацыі адрасоў ДАР/ФІАС з пакетнай апрацоўкай табліц на Node.js.**

- 10-узроўневая стандартызацыя адрасоў па правілах ДАР і ФІАС у адпаведнасці з Пастановай № 1221.
- Інтэлектуальны пошук і аўтадапаўненне адрасных аб'ектаў з выпраўленнем памылак друку ў рэальным часе.
- Пакетная праверка і нармалізацыя табліц Excel і CSV праз Express, Multer і SheetJS (xlsx).
- Падтрымка працы з даведнікамі АДРЮЛ і БІК, а таксама выяўленне дублікатаў у масівах даных.
- Аўтаномны імпарт базы ДАР праз scripts/import_gar.js і экспарт справаздач у Excel, CSV і JSON.

Кланіруйце рэпазіторый, выканайце npm install, імпартуйце базу праз npm run import-gar і запусціце сервер камандай npm start або выкарыстайце Portable.zip з Releases.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Высокоскоростной движок поиска, валидации и 10-уровневой стандартизации адресов ГАР/ФИАС на базе Node.js с пакетной обработкой таблиц.**

- 10-уровневая стандартизация адресов по реестрам ГАР и ФИАС согласно правилам Минстроя и Постановлению № 1221.
- Высокоскоростной поиск и автодополнение адресов с исправлением опечаток в реальном времени.
- Пакетная проверка, структурирование и поиск дубликатов в таблицах Excel и CSV через Express, Multer и SheetJS (xlsx).
- Поддержка работы со справочниками ЕГРЮЛ и БИК наряду с разбором адресных строк.
- Автономный импорт базы ГАР скриптом scripts/import_gar.js и экспорт отчетов в Excel, CSV и JSON.

Склонируйте репозиторий, выполните npm install, загрузите базу командой npm run import-gar и запустите сервер через npm start либо скачайте Setup.exe / Portable.zip из Releases.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Швидкісний рушій пошуку, валідації та 10-рівневої стандартизації адрес ГАР/ФІАС на Node.js із пакетною обробкою таблиць.**

- 10-рівнева стандартизація адрес за реєстрами ГАР і ФІАС відповідно до правил Мінбуду та Постанови № 1221.
- Швидкісний пошук та автодоповнення адрес із виправленням одруківок у реальному часі.
- Пакетна перевірка, нормалізація та виявлення дублікатів у таблицях Excel і CSV через Express, Multer і SheetJS (xlsx).
- Підтримка роботи з довідниками ЄДРЮО та БІК поряд із розбором адресних рядків.
- Автономний імпорт бази ГАР скриптом scripts/import_gar.js та експорт результатів у Excel, CSV і JSON.

Клонуйте репозиторій, виконайте npm install, імпортуйте базу через npm run import-gar і запустіть сервер командою npm start або скористайтеся Setup.exe / Portable.zip із Releases.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**Node.js پر مبنی تیز رفتار 10-سطحی GAR/FIAS پتہ معیار بندی، تصدیق اور بیچ اسپریڈشیٹ پروسیسنگ انجن۔**

- حکم نامہ نمبر 1221 کے مطابق GAR اور FIAS کے 10 درجوں پر مبنی پتوں کی معیار بندی۔
- ٹائپنگ کی غلطیوں کی اصلاح کے ساتھ تیز رفتار پتہ تلاش اور ریئل ٹائم آٹو کمپلیٹ سہولت۔
- Express، Multer اور SheetJS (xlsx) کے ذریعے Excel اور CSV فائلوں کی بیچ جانچ اور ڈپلیکیٹ شناخت۔
- پتہ تجزیے کے ساتھ EGRUL اور BIK حوالہ جاتی معلومات کے لیے مربوط معاونت۔
- مقامی GAR ڈیٹا بیس امپورٹ اسکرپٹ اور Excel، CSV اور JSON فارمیٹس میں صاف برآمد۔

ریپوزٹری کلون کریں، npm install چلائیں، npm run import-gar سے ڈیٹا درآمد کریں اور npm start سے سرور شروع کریں یا Releases سے Setup.exe یا Portable.zip حاصل کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**محرك عالي السرعة للبحث والتحقق وتوحيد العناوين عبر 10 مستويات GAR وFIAS مع معالجة مجمعة للجداول على Node.js.**

- توحيد العناوين وفق 10 مستويات من سجلات GAR وFIAS بحسب قواعد البناء والمرسوم 1221.
- بحث فوري وإكمال تلقائي ذكي للعناوين مع تصحيح الأخطاء المطبعية أثناء الكتابة.
- معالجة مجمعة لملفات Excel وCSV عبر Multer وSheetJS لكشف التكرارات وتنظيف القوائم.
- دعم التحقق من بيانات الجهات والرموز المصرفية (EGRUL وBIK) مع واجهة ويب تفاعلية.
- تصدير النتائج المهيكلة بصيغ Excel وCSV وJSON مع أداة استيراد محلية لقاعدة GAR.

استنسخ المستودع ونفّذ npm install ثم npm run import-gar وابدأ الخادم عبر npm start أو نزّل حزمة Portable.zip عند توفرها.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**Node.js पर आधारित उच्च-गति 10-स्तरीय GAR/FIAS पता मानकीकरण, सत्यापन और बैच स्प्रेडशीट प्रोसेसिंग इंजन।**

- डिक्री संख्या 1221 और मंत्रालय के नियमों के अनुसार 10-स्तरीय GAR तथा FIAS पता मानकीकरण।
- टाइपिंग त्रुटि सुधार के साथ त्वरित पता खोज और रीयल-टाइम ऑटोकम्पलीट सुझाव।
- Express, Multer और SheetJS (xlsx) के माध्यम से Excel व CSV सूचियों का बैच सत्यापन और डुप्लिकेट पहचान।
- पता पार्सिंग के साथ EGRUL और BIK संदर्भ डेटा के लिए एकीकृत समर्थन।
- लोकल GAR डेटाबेस इम्पोर्ट स्क्रिप्ट और Excel, CSV व JSON में स्वच्छ एक्सपोर्ट।

रिपॉजिटरी क्लोन करके npm install चलाएं, npm run import-gar से डेटा इम्पोर्ट करें और npm start से सर्वर शुरू करें या Releases से Setup.exe / Portable.zip डाउनलोड करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**Node.js-এ নির্মিত উচ্চ-গতির ১০-স্তরের GAR/FIAS ঠিকানা প্রমিতকরণ, যাচাইকরণ এবং ব্যাচ স্প্রেডশিট প্রক্রিয়াকরণ ইঞ্জিন।**

- ডিক্রি নং ১২২১ অনুসারে GAR ও FIAS-এর ১০ স্তরের ঠিকানা প্রমিতকরণ ও যাচাইকরণ।
- টাইপো সংশোধনসহ তাৎক্ষণিক ঠিকানা অনুসন্ধান এবং রিয়েল-টাইম অটোকমপ্লিট সাজেশন।
- Express, Multer এবং SheetJS (xlsx) ব্যবহার করে হাজার হাজার ঠিকানার ব্যাচ Excel ও CSV প্রক্রিয়াকরণ।
- ডুপ্লিকেট শনাক্তকরণ এবং EGRUL ও BIK রেফারেন্স তথ্যের সমন্বিত সমর্থন।
- বিল্ট-ইন স্ক্রিপ্টের মাধ্যমে স্থানীয় GAR ডাটাবেস আমদানি এবং Excel, CSV ও JSON-এ রপ্তানি।

রিপোজিটরি ক্লোন করে npm install চালান, npm run import-gar দিয়ে ডাটাবেস আমদানি করুন এবং npm start দিয়ে সার্ভার চালু করুন বা Releases থেকে Setup.exe ও Portable.zip ব্যবহার করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**Node.js製の高速10階層GAR/FIAS住所標準化・検索・一括スプレッドシート検証エンジン。**

- 政令第1221号および省令基準に準拠したGAR/FIASの10階層住所標準化エンジン。
- 入力ミスの補正に対応した高速な住所検索およびリアルタイム補完機能。
- Express・Multer・SheetJS (xlsx) を用いたExcel/CSV一括検証と重複データの検出。
- 住所解析とあわせたEGRULおよびBIK参照データの検索・照合サポート。
- ローカルGARデータベースのCLIインポートとExcel・CSV・JSON形式への出力。

リポジトリを複製して npm install を実行し、npm run import-gar でデータを取り込んだ後 npm start で起動するか、Releases から Setup.exe または Portable.zip を取得してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**基于 Node.js 的高速十级 GAR/FIAS 地址检索、校验与批量表格标准化引擎。**

- 依据建设部规范及第1221号法令执行GAR与FIAS十级地址标准化处理。
- 支持实时纠错的高速地址检索与自动补全提示功能。
- 基于Express、Multer与SheetJS (xlsx)实现Excel和CSV表格的批量校验、结构化与去重。
- 在地址解析之外同步支持EGRUL企业登记与BIK银行代码上下文查询。
- 内置本地GAR索引导入脚本并支持将结果导出为Excel、CSV和JSON格式。

克隆仓库并运行 npm install，通过 npm run import-gar 导入本地数据后执行 npm start 启动服务，或从 Releases 下载 Setup.exe 与 Portable.zip。

</div>

</details>
