# Классификация тональности отзывов на русском языке (RuReviews, 3 класса)

Командный проект по курсу «Нейронные сети». Система определяет тональность отзыва на русском языке по трём классам: `negative`, `neutral`, `positive`.

## Команда и вклад участников

- **[Мартиросян Мане]** — подготовка данных, baseline-модель, обучение и оценка нейросетевых моделей (BiLSTM, RuBERT), сохранение метрик и результатов.
- **[Ажгалиева Александра]** — постановка задачи, технический отчёт, презентация, README, таблица экспериментов, анализ ограничений и ответственного применения, подготовка демонстрации и защиты.

## Данные

- **Источник:** датасет RuReviews — *An Automatically Annotated Sentiment Analysis Dataset for Product Reviews in Russian* (S. Smetanin, M. Komarov, IEEE CBI 2019).
  Репозиторий: `https://github.com/sismetanin/rureviews`
  Файл: `women-clothing-accessories.3-class.balanced.csv`
  Прямая ссылка: `https://raw.githubusercontent.com/sismetanin/rureviews/master/women-clothing-accessories.3-class.balanced.csv`
- **Лицензия датасета:** Apache License 2.0 (см. `LICENSE` в репозитории первоисточника).
- **Исходный датасет:** 90 000 отзывов (по 30 000 на класс), сформирован авторами из 821k отзывов на женскую одежду и аксессуары; 5-балльная шкала сведена к 3 классам (negative / neutral / positive), применён undersampling для баланса классов.
- **Подвыборка проекта:** из исходных 90 000 отобрано **15 000 отзывов** — стратифицированно по 5 000 на класс. Это ограничение связано с ресурсами бесплатного Google Colab (RuBERT ~180M параметров).
- **Очистка и подготовка:** [ДОПОЛНИТЬ: удалялись ли дубликаты до/после отбора 15 000; итоговое число после очистки; пропуски; длины текстов — взять из финального ноутбука].
- **Разбиение:** стратифицированно на train / val / test с `random_state=42`: [ДОПОЛНИТЬ: итоговые размеры сплитов, например 10 500 / 2 250 / 2 250].
- **Проверка утечек:** пересечения train/val/test по текстам равны 0 ([ДОПОЛНИТЬ: подтвердить по финальному ноутбуку]).

## Структура репозитория

```text
.
├── README.md
├── LICENSE
├── notebook.ipynb
├── requirements.txt
├── report.docx
├── presentation.pptx
└── results/
    ├── data_config.json
    ├── baseline_metrics.json
    ├── bilstm_metrics.json
    ├── rubert_metrics.json
    ├── experiments.csv
    └── ...
