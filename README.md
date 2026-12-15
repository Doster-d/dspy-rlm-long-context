# Программирование LLM-систем с большим контекстом

Алексеев Дмитрий Александрович

Сравнение `dspy.ChainOfThought` и `dspy.RLM` на задачах агрегации данных. Оба модуля используют одну LLM через OpenRouter. Эксперимент измеряет качество ответов, время выполнения и расход токенов при увеличении размера контекста.

## Запуск в Google Colab

1. Откройте [Google Colab](https://colab.research.google.com/). В меню «Файл» выберите «Открыть блокнот», затем вкладку GitHub. Укажите адрес этого репозитория и откройте `demo.ipynb`. Можно также скачать ноутбук и загрузить его в Colab.
2. Создайте [API-ключ OpenRouter](https://openrouter.ai/keys). Добавьте ключ в Colab Secrets под именем `OPENROUTER_API_KEY` и разрешите доступ к нему для ноутбука.
3. В ячейке «Модель» укажите идентификатор текстовой модели из [каталога бесплатных моделей](https://openrouter.ai/collections/free-models). В сохраненном эксперименте использовалась `meta/muse-ember-1.1:free`.
4. Выполните ячейки последовательно. Первая ячейка устанавливает DSPy 3.5.0 с интерпретатором Deno и зависимости для загрузки датасетов. Полный список используемых Python-пакетов указан в `requirements.txt`; остальные пакеты предустановлены в Colab.

GPU не требуется: вычисления LLM выполняет OpenRouter, Python-код RLM выполняется в среде Colab. Для запуска нужен доступ к OpenRouter и Hugging Face. Бесплатные модели имеют ограничения частоты запросов и доступности. При необходимости измените `MODEL_ID` и размеры контекста.

## Сценарии

| Задача | Операция | Метрика |
| --- | --- | --- |
| `Single-Needle` | Найти версию по идентификатору развертывания | Exact Match |
| `Multi-hop` | Найти длительность отката через связанный инцидент | Exact Match |
| `Aggregation` | Подсчитать уникальные откаты сервиса и сумму их длительностей | Exact Match |
| `OOLONG-Pairs` | Найти пары пользователей по категориям их вопросов | F1 |

Для журнала событий установите `TASK`, `CONTEXT_SIZES` (в единицах по 1024 токена) и `SEED` в ячейке «Контекст и задача». По умолчанию выполняется `Aggregation` на 8, 32, 64, 128 и 512 тыс. токенов. Ячейка «Траектория RLM» показывает код, который модель генерировала и выполняла; размер контекста выбирается через `TRACE_SIZE`.

Для OOLONG-Pairs используются файлы с эталонными парами из `mit-oasys/oolong-pairs` и тексты без меток из `oolongbench/oolong-synth`. Ноутбук запускает этот эксперимент после журнала событий на размерах из `OOLONG_SIZES`. Вопрос фиксируется для всех размеров.

## Данные и результаты

- [`examples/log.txt`](examples/log.txt) – небольшой пример журнала событий; [`examples/expected.json`](examples/expected.json) – ожидаемые ответы для этого примера и полного эксперимента с `SEED=42`.
- [`results/log.csv`](results/log.csv) и [`results/oolong.csv`](results/oolong.csv) – метрики, перенесенные из таблиц сохраненного прогона ноутбука (F1 округлена как в выводе, ошибки указаны по типу). Графики: [журнал событий](results/log.png), [OOLONG-Pairs](results/oolong.png).

При запуске ноутбук записывает ответы, оценки, статусы, показатели использования LLM и траектории RLM в `rlm_results.json` в рабочей директории Colab. Скачайте его через панель файлов Colab после эксперимента. Результаты могут отличаться при повторном запуске.

## Источники

- [DSPy – документация](https://dspy.ai/current/)
- [DSPy – RLM](https://dspy.ai/current/api/modules/RLM/)
- [DSPy – исследование контекста с RLM](https://dspy.ai/current/diving-deeper/rlm/)
- [DSPy – ChainOfThought](https://dspy.ai/current/api/modules/ChainOfThought/)
- [DSPy 3.5.0 – исходный код и релиз](https://github.com/stanfordnlp/dspy/releases/tag/3.5.0)
- [OpenRouter – документация](https://openrouter.ai/docs/)
- [Recursive Language Models (Zhang, Kraska, Khattab)](https://arxiv.org/abs/2512.24601)
- [OOLONG: Evaluating Long Context Reasoning and Aggregation Capabilities](https://arxiv.org/abs/2511.02817)
- [OOLONG-Pairs](https://huggingface.co/datasets/mit-oasys/oolong-pairs)
- [OOLONG-Synth](https://huggingface.co/datasets/oolongbench/oolong-synth)
