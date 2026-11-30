# TKgprSCAN: GPR (Ground Penetrating Radar) software for radargram analysis and 3D site modeling

[Website](https://tkgprscan.com/en/index.html) · [Download](https://tkgprscan.com/download.html) · [Examples](https://tkgprscan.com/examples.html) · [Video guide](https://www.youtube.com/watch?v=oD5LcchSv7U) · [YouTube](https://www.youtube.com/@TKgprScan) · [Telegram](https://t.me/tkgprscan)

**Languages:** [English](#english) · [Русский](#русский) · [Deutsch](#deutsch) · [中文](#中文) · [العربية](#العربية)

![3D view of detected objects](https://tkgprscan.com/images/screen_3dview.jpg)

> This repository holds the product description only. It contains no source code.

## English

**TKgprSCAN** is GPR software for Windows 10/11: radargram analysis, automatic interpretation, 3D site modeling and reports.

- SGY / SEG-Y import from any manufacturer's georadar
- Filters: Dewow, DC-offset removal, band-pass, AGC, cross-profile noise suppression
- Detection and classification of targets: metal, voids, pipes, natural ground heterogeneity
- Depth estimation calibrated to soil type and antenna frequency
- Object map, C-scan depth slices, 3D volume
- Expert report with depths and confidence level
- Optional AI review through your local Ollama or your own cloud key

Used in archaeology, utility locating, construction and concrete inspection, geology and void detection.

Analysis runs on a server, so uploading SGY files requires internet. The program does not connect to a GPR or record data. Results are advisory and must be verified on site.

Free 1-day trial; paid plans for 3 days, a month, 6 months and a year. Open to cooperation with GPR manufacturers: [partners page](https://tkgprscan.com/partners.html).

### Real survey example

| Raw radargram | Object map |
|---|---|
| ![Raw radargram](https://tkgprscan.com/images/real_burial_raw.jpg) | ![Object map](https://tkgprscan.com/images/real_burial_objectmap.jpg) |
| **C-scan depth slice** | **3D volume** |
| ![C-scan](https://tkgprscan.com/images/real_burial_cscan.jpg) | ![3D volume](https://tkgprscan.com/images/real_burial_3d.jpg) |

## Русский

**TKgprSCAN** — программа для георадара под Windows 10/11: анализ радарограмм, автоматическая интерпретация, 3D-модель участка и отчёты.

- Импорт SGY / SEG-Y с георадара любого производителя
- Фильтры: Dewow, удаление постоянной составляющей, полосовой, AGC, подавление помех по соседним профилям
- Поиск и классификация объектов: металл, пустоты, трубы, неоднородности грунта
- Расчёт глубины с учётом типа грунта и частоты антенны
- Карта объектов, план по глубине (C-scan), 3D-объём
- Экспертный отчёт с глубинами и достоверностью
- Разбор от ИИ по желанию: через ваш локальный Ollama или ваш облачный ключ

Применение: археология, поиск коммуникаций, обследование бетона и конструкций, геология, поиск пустот.

Анализ выполняется на сервере, для загрузки SGY-файлов нужен интернет. Программа не подключается к георадару и не записывает данные. Результаты оценочные и проверяются на месте.

Пробный период 1 день бесплатно; тарифы на 3 дня, месяц, полгода и год. Сайт: https://tkgprscan.com/

## Deutsch

**TKgprSCAN** ist eine Georadar-Software für Windows 10/11: Radargramm-Analyse, automatische Interpretation, 3D-Standortmodell und Berichte.

- SGY / SEG-Y-Import von Georadargeräten aller Hersteller
- Filter: Dewow, DC-Offset-Korrektur, Bandpass, AGC, profilübergreifende Störunterdrückung
- Erkennung und Klassifizierung: Metall, Hohlräume, Rohre, natürliche Bodeninhomogenitäten
- Tiefenberechnung nach Bodenart und Antennenfrequenz
- Objektkarte, C-Scan-Tiefenschnitte, 3D-Volumen
- Expertenbericht mit Tiefen und Konfidenzwerten; optional KI-Analyse per lokalem Ollama oder eigenem Cloud-Key

Die Analyse läuft auf einem Server, zum Hochladen der SGY-Dateien ist Internet nötig. Ergebnisse sind Schätzwerte und vor Ort zu prüfen.

1 Tag kostenlos testen. Website: https://tkgprscan.com/de/index.html

## 中文

**TKgprSCAN** 是一款适用于 Windows 10/11 的探地雷达 (GPR) 软件：雷达剖面分析、自动解释、场地三维建模与报告生成。

- 支持任意厂商探地雷达的 SGY / SEG-Y 数据导入
- 滤波处理：Dewow、去直流偏置、带通滤波、AGC、跨剖面噪声抑制
- 目标识别与分类：金属、空洞、管道、天然地层不均匀体
- 结合土壤类型与天线频率估算深度
- 目标分布图、C-scan 深度切片、三维数据体
- 专家报告（深度与置信度）；可选 AI 解读（本地 Ollama 或自有云端密钥）

分析在服务器上完成，上传 SGY 文件需要联网。结果仅供参考，须现场核实。

免费试用 1 天。网站：https://tkgprscan.com/zh/index.html

## العربية

برنامج **TKgprSCAN** لرادار اختراق الأرض (GPR) على نظام Windows 10/11: تحليل المقاطع الرادارية والتفسير التلقائي ونمذجة الموقع ثلاثية الأبعاد وإعداد التقارير.

- استيراد ملفات SGY / SEG-Y من أجهزة جميع الشركات المصنعة
- مرشحات: Dewow وإزالة الانحياز المستمر ومرشح تمرير النطاق وAGC وتقليل الضوضاء بين المقاطع
- كشف الأهداف وتصنيفها: معادن وفراغات وأنابيب وعدم تجانس طبيعي في التربة
- تقدير العمق حسب نوع التربة وتردد الهوائي
- خريطة الأهداف وشرائح العمق (C-scan) والحجم ثلاثي الأبعاد
- تقرير خبير بالأعماق ودرجة الثقة، وتحليل اختياري بالذكاء الاصطناعي عبر Ollama المحلي أو مفتاحك السحابي

يتم التحليل على خادم، لذا يتطلب رفع ملفات SGY اتصالاً بالإنترنت. النتائج تقديرية ويجب التحقق منها ميدانياً.

تجربة مجانية ليوم واحد. الموقع: https://tkgprscan.com/ar/index.html

---

## Contact

- Website: https://tkgprscan.com
- Email: tkgprscan@gmail.com
- Telegram: https://t.me/tkgprscan
- Phone: +995593169580
