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
- **Подвыборка проекта:** из исходных 90 000 отобрано **3 000 отзывов** — стратифицированно по 1 000 на класс. Это ограничение связано с необходимостью уложиться в бесплатные ресурсы Google Colab и обеспечить быструю воспроизводимость.
- **Очистка и подготовка:** удалены дубликаты по тексту до разбиения (исходный 90 000 → 87 321 уникальных). Исправлена опечатка в метке neautral → neutral. Пропусков нет. Тексты — русскоязычные отзывы на одежду и аксессуары.
- **Разбиение:** стратифицированно на train / val / test с `random_state=42`: 3 000 / 3 000 / 3 000 (по 1 000 на класс в каждом сплите).
- **Проверка утечек:** пересечения train/val/test по текстам равны 0 (подтверждено в ноутбуке).

## Результаты (test)

| Модель | F1-macro | ROC-AUC |
|---|---|---|
| RuBERT-tiny2 | 0.7207 | 0.8788 |
| Baseline TF-IDF + LogReg | 0.7171 | 0.8674 |
| BiLSTM | 0.3656 | 0.5912 |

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
