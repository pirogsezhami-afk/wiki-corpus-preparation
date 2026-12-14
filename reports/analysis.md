# Мирошниченко Злата. Тестовое задание: подготовка корпуса Wikipedia

## 1. Анализ 

Для составления статистики по сырым статьям использовался парсер Википедии mwparserfromhell. Для того, чтобы код можно было использовать на любом устройстве, я сделала его в google colab, так можно избежать проблем с установкой mwparserfromhell и поиском файла со статьями. Для работы кода нужно, чтобы исходный файл назывался articles_raw_1000.jsonl. 

Считается: total_articles (сколько всего было дано статей); заполненность полей page_id, title, text, revision_timestamp; минимальное и максимальное количество слов в тексте (min, max), среднее (mean), медиана (median); самая ранняя дата ревизии (min в revision_timestamp), самая поздняя (max); далее считаются артефакты статьи с учетом наличия ошибок при работе mwparserfromhell (сбои считаются в parse_errors).

Артефакты.

Структура статьи (structure): заголовки (headings) - сколько всего в статьях (total), всего статей с ними (articles_with), какой это процент от общего числа (coverage_pct); таблицы (tables) и списки (list_items) аналогично.

Вики-разметка: ссылки на статьи (wikilinks_article) - сколько всего в статьях (total), всего статей с ними (articles_with), какой это процент от общего числа (coverage_pct); ссылки на файл (wikilinks_file), категорию (wikilinks_category), интервики (wikilinks_interwiki), шаблоны/проекты, прочее (wikilinks_other), внешние ссылки (external_links), жирный текст (bold_spans), курсив (italic_spans) аналогично.

Технический мусор: шаблоны (templates) - сколько всего в статьях (total), всего статей с ними (articles_with), какой это процент от общего числа (coverage_pct); теги сносок (ref_tags), прочие HTML-теги (html_tags_other), HTML-мнемоники (html_entities), комментарии (comments), magic words (magic_words) аналогично. 

В конце выводятся топ-25 шаблонов и топ-25 HTML-тегов. Статистика сохраняется в файл `stats.json` в колабе. 

Содержание полученного файла:

{
  "basic": {
    "total_articles": 1000,
    "fields_present": {
      "page_id": 1000,
      "title": 1000,
      "text": 1000,
      "revision_timestamp": 1000
    },
    "text_length": {
      "min": 106,
      "max": 129733,
      "mean": 7860.8,
      "median": 4409.5
    },
    "revision_timestamp": {
      "min": "2008-01-09T09:03:57Z",
      "max": "2026-09-30T10:46:37Z"
    }
  },
  "artifacts": {
    "parse_errors": 0,
    "structure": {
      "headings": {
        "total": 5254,
        "articles_with": 924,
        "coverage_pct": 92.4
      },
      "tables": {
        "total": 353,
        "articles_with": 131,
        "coverage_pct": 13.1
      },
      "list_items": {
        "total": 11307,
        "articles_with": 870,
        "coverage_pct": 87.0
      }
    },
    "wiki_markup": {
      "wikilinks_article": {
        "total": 43114,
        "articles_with": 1000,
        "coverage_pct": 100.0
      },
      "wikilinks_file": {
        "total": 808,
        "articles_with": 281,
        "coverage_pct": 28.1
      },
      "wikilinks_category": {
        "total": 3213,
        "articles_with": 844,
        "coverage_pct": 84.4
      },
      "wikilinks_interwiki": {
        "total": 0,
        "articles_with": 0,
        "coverage_pct": 0.0
      },
      "wikilinks_other": {
        "total": 3,
        "articles_with": 3,
        "coverage_pct": 0.3
      },
      "external_links": {
        "total": 9618,
        "articles_with": 747,
        "coverage_pct": 74.7
      },
      "bold_spans": {
        "total": 7673,
        "articles_with": 989,
        "coverage_pct": 98.9
      },
      "italic_spans": {
        "total": 15476,
        "articles_with": 992,
        "coverage_pct": 99.2
      }
    },
    "technical_garbage": {
      "templates": {
        "total": 24538,
        "articles_with": 999,
        "coverage_pct": 99.9
      },
      "ref_tags": {
        "total": 6475,
        "articles_with": 650,
        "coverage_pct": 65.0
      },
      "html_tags_other": {
        "total": 54844,
        "articles_with": 1000,
        "coverage_pct": 100.0
      },
      "html_entities": {
        "total": 410,
        "articles_with": 61,
        "coverage_pct": 6.1
      },
      "comments": {
        "total": 1358,
        "articles_with": 144,
        "coverage_pct": 14.4
      },
      "magic_words": {
        "total": 5,
        "articles_with": 5,
        "coverage_pct": 0.5
      }
    },
    "top_templates": [
      [
        "cite web",
        3043
      ],
      [
        "флаг",
        1010
      ],
      [
        "!",
        975
      ],
      [
        "население",
        769
      ],
      [
        "примечания",
        715
      ],
      [
        "sfn",
        711
      ],
      [
        "книга",
        658
      ],
      [
        "wayback",
        557
      ],
      [
        "iw",
        529
      ],
      [
        "lang-en",
        441
      ],
      [
        "nts",
        345
      ],
      [
        "гандболм",
        319
      ],
      [
        "y",
        316
      ],
      [
        "ref",
        305
      ],
      [
        "вфильме",
        284
      ],
      [
        "coord-simple",
        278
      ],
      [
        "статья",
        242
      ],
      [
        "внешние ссылки",
        218
      ],
      [
        "флагификация",
        213
      ],
      [
        "медаль",
        179
      ],
      [
        "ф1т",
        179
      ],
      [
        "bt",
        149
      ],
      [
        "флаг россии",
        148
      ],
      [
        "вс",
        143
      ],
      [
        "cite news",
        143
      ]
    ],
    "top_html_tags": [
      [
        "td",
        23766
      ],
      [
        "li",
        12064
      ],
      [
        "ref",
        6475
      ],
      [
        "tr",
        4902
      ],
      [
        "i",
        3917
      ],
      [
        "b",
        3775
      ],
      [
        "br",
        2258
      ],
      [
        "th",
        2039
      ],
      [
        "small",
        593
      ],
      [
        "table",
        356
      ],
      [
        "dd",
        308
      ],
      [
        "math",
        187
      ],
      [
        "sub",
        153
      ],
      [
        "sup",
        135
      ],
      [
        "gallery",
        71
      ],
      [
        "hr",
        58
      ],
      [
        "dt",
        51
      ],
      [
        "span",
        35
      ],
      [
        "noinclude",
        30
      ],
      [
        "center",
        25
      ],
      [
        "big",
        25
      ],
      [
        "blockquote",
        21
      ],
      [
        "div",
        16
      ],
      [
        "nowiki",
        12
      ],
      [
        "references",
        9
      ]
    ]
  }
}

Ссылка на код анализа в google colab: https://colab.research.google.com/drive/18VfAEILttbpJCh1wJ9IPzThwFKiqVxqY?usp=sharing


## 2. Очистка

Очистка проводится главным образом при помощи модуля re. Очищаются табы, две пустые строки подряд, непарные теги, HTML-теги, нераспознанные таблицы ({| … |}), рассматриваются обозначения прикрепленных файлов на русском и английском ("Файл:", "Изображение:", "File:", "Image:", "Медиа:", «Media:"), категорий ("Категория:", «Category:"), шаблонов ("Шаблон:", "Template:"), проектов википедии ("Википедия:", "Wikipedia:", "Проект:", "Портал:", "Help:", "Справка:"), интервики, указание на язык ({{lang-xx|термин}}).

Если ссылка служебная (на файл/категорию/интервики/шаблон/проект) - удаляется целиком.

Убираются шаблоны {{…}} с учетом баланса скобок, маркером (## / ### …) сохраняются уровни заголовков, неразрывные пробелы заменяются на обычные, убираются маркеры жирного текста, курсива, магические слова.

На выходе - сводка по тому, сколько статей было очищено (появляется с шагом в 200 статей), а также файл с очищенными статьями `articles_cleaned.jsonl`. Файл прикрепила в `data/processed/articles_cleaned.jsonl`

Ссылка на код очистки в google colab: https://colab.research.google.com/drive/1mzV2vMYMMEzE9EVr9UYa8ciT8YNej4Vq?usp=sharing

## 3. Индексация

Для индексации нужно загрузить в colab полученный после очистки файл articles_cleaned.jsonl. Стоп-слова взяты из https://github.com/stopwords-iso/stopwords-ru/blob/master/stopwords-ru.txt, учтены одиночные буквы и римские цифры, которые не несут смысла. При индексации стоп-слова пропускаются.

Токенизатор: «слово» = последовательность букв/цифр, внутри которой допускаются дефис и апостроф.

Лемматизатор: pymorphy3; приводит словоформу к её лемме, возвращает несколько вариантов разбора, из которых берется первый (статистически наиболее вероятный). Для неизвестных слов возвращает само слово в нижнем регистре.

При анализе документа: Текст —> список (лемма, позиция в токенах) для всех значимых лемм.

Далее строится инвертированный индекс и статистика.

На выходе получаются три файла в папке index: `documents.jsonl` (построчно, по одной записи на документ), `inverted_index.json` (инвертированный индекс), `meta.json` (параметры индекса).

Ссылка на код индексации в google colab: https://colab.research.google.com/drive/1CV7kEOYsZbQuGnuOwwQ8gxH8EFuhpMXl?usp=sharing