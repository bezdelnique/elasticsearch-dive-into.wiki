# Погружение в Elasticsearch
Мне было немного сложно вникнуть в парадигму ES. Решил описать свой опыт понимания. Не претендую на эксперта и истину последней инстанции.

# С чего начать
Начать нужно с чтения статьи на Хабре: [Основы Elasticsearch](https://habrahabr.ru/post/280488/). Комментарии к статье можно тоже почитать.

**Что должно остаться в голове?**
1. Запросы выполняются через API JSON 
2. Результат возвращается также в формате JSON
3. Есть понимание как помещать данные в ES и производить базовые запросы к нему
4. Есть вопросы что такое анализатор и маппинг
5. Есть вопросы как же начать использовать ES

В статье проводят аналогию между с реляционными БД: индекс(index) - БД и тип(type) - таблица. Не стоит так относится к ES. Индекс - это индекс и ничего больше. В документации по ES не рекомендуют помещать в один индекс данные с разной структурой. Но делать так можно и будет работать. Для себя избрал подход один индекс для данных одной структуры. 

К ES нужно относиться как индексу который можно тонко настраивать и по которому можно тонко искать. 


# Как использовать материал
1. Прочитать эту статью до конца не переходя по внешним ссылкам
2. Выполнить примеры по созданию индексов и базовым запросам к ES
3. Прочитать статью ещё раз тыкая во все ссылки
4. Начать реализовать поставленную задачу


# Постановка задачи
Передо мной стояли следующие задачи
1. Предиктивный поиск (Suggest search \ Predictive search \ Search word completion)
2. Полнотекстовый поиск с подсветкой результатов поиска

Мои данные - база словарей: понятие (word), значение (description), идентификатор словаря (dict_id).

# Общая информации о ES
1. _Настройки анализатора_ - это то как данные будут индексироваться при добавлении в базу и на этапе поиска;
2. Анализатор с названием _default_ применяется ко всем полям индекса;
3. Маппинг - это описание структуры данных. Если просто добавить данные в индекс ES сам создаст структуру для них;
4. Результаты запроса сортируются по-полю __score_. _score - это цифра соответствия строки заданному запросу (релевантность). Важный момент - мы можем влиять на _score;
5. Подсветка вхождения поискового запроса в выдаче (_highlight_) - это ещё один подзапрос. В документации некоторое кол-во текста отведено влияние выбранного алгоритма подсветки на производительность.
6. В ES можно хранить одни и те же данные проиндексированные разными способами. Тут можно играть со _score в полную силу. Это нам пригодится при создании предиктивного поиска.

## Моя версия сервера ES
```json
$ curl -XGET 'http://localhost:9200/?pretty'
{
  "name" : "bezdelnique-node",
  "cluster_name" : "bezdelnique-cluster",
  "cluster_uuid" : "G1foD341Rq6ezUa0XfDF0A",
  "version" : {
    "number" : "2.4.4",
    "build_hash" : "fcbb46dfd45562a9cf00c604b30849a6dec6b017",
    "build_timestamp" : "2017-01-03T11:33:16Z",
    "build_snapshot" : false,
    "lucene_version" : "5.5.2"
  },
  "tagline" : "You Know, for Search"
}
```

## GUI для ES
Google ищет [jettro/elasticsearch-gui](https://github.com/jettro/elasticsearch-gui) в первую очередь, но гораздо**(ГОРАЗДО!)** лучше [mobz/elasticsearch-head](https://github.com/mobz/elasticsearch-head).

Плагины для ES под Ubuntu ставятся так
```
$ sudo -i
$ cd /usr/local/share/
$ bin/plugin install jettro/elasticsearch-gui
$ bin/plugin list
```

GUI доступен по адресу
http://localhost:9200/_plugin/head/

Интерфейс стоит использовать для тестирования запросов, просмотра данных, проверки состояния сервера. Интерфейсом CURL стоит овладеть, ибо 90% примеров в интернете демонстрируется с его использованием.

# Статьи в тему морфологии и нормализации текста
1. [Стемминг](https://ru.wikipedia.org/wiki/%D0%A1%D1%82%D0%B5%D0%BC%D0%BC%D0%B8%D0%BD%D0%B3)
2. [Лемматизация](https://ru.wikipedia.org/wiki/%D0%9B%D0%B5%D0%BC%D0%BC%D0%B0%D1%82%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F)


# Полнотекстовый поиск
1. Реализацию полнотекстового делал прямо по статье habr которую упоминал в начале: 
[Основы Elasticsearch](https://habrahabr.ru/post/280488/);
2. Подсветку делал по доке 
[Elasticsearch highlight](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-highlighting.html);
3. Сначала покажу конфигурацию и запросы. В конце будет ссылка на живой пример.

## Конфигурация индекса
1. Настройка фильтров ru_stop, ru_stemmer
2. Создание своего анализатора с именем default (применяется ко всем полям)

```json
$ curl -XGET 'http://localhost:9200/dict_search/_settings?pretty'
{
  "dict_search" : {
    "settings" : {
      "index" : {
        "creation_date" : "1492181412632",
        "analysis" : {
          "filter" : {
            "ru_stop" : {
              "type" : "stop",
              "stopwords" : "_russian_"
            },
            "ru_stemmer" : {
              "type" : "stemmer",
              "language" : "russian"
            }
          },
          "analyzer" : {
            "default" : {
              "filter" : [ "lowercase", "ru_stop", "ru_stemmer" ],
              "char_filter" : "html_strip",
              "type" : "custom",
              "tokenizer" : "standard"
            }
          }
        },
        "number_of_shards" : "1",
        "number_of_replicas" : "0",
        "uuid" : "W6vDIRvPQIWRBdu9ezG-BQ",
        "version" : {
          "created" : "2040499"
        }
      }
    }
  }
}
```

## Маппинг полей
Маппинг не используется. ES сам бы создал такую структуру данных при добавлении первой записи.

```json
$ curl -XGET "localhost:9200/dict_search/_mapping?pretty"
{
  "dict_search" : {
    "mappings" : {
      "words_search" : {
        "properties" : {
          "description" : {
            "type" : "string"
          },
          "dict_id" : {
            "type" : "integer"
          },
          "id" : {
            "type" : "integer"
          },
          "word" : {
            "type" : "string"
          }
        }
      }
    }
  }
}
```
    
## Поисковый запрос по нескольким полям с подсветкой результата
1. По-умолчанию ES выдаёт 10 строчек, просим его вернуть 100
2. Ищем по-двум полям, при этом для поля word ставим повышенный приоритет. Это повысит значение _score для строчек у которых поле word содержит искомую фразу. _Не могу найти страницу в документации ES найти откуда я это взял такой формат для задания boost: word^1._ 
3. best_fields - устредняет значение _score каждого результата. (score_field1 + score_field2) / 2. Мне показалось что так выдача получается более релеватной. [Статья про best_fields](https://www.elastic.co/guide/en/elasticsearch/guide/current/_best_fields.html)
4. Стоит прочитать статью: [Multi Match Query](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-match-query.html)

```json
curl -XGET 'localhost:9200/dict_search/_search?pretty' -H 'Content-Type: application/json' -d'
{
    "size" : 100,
    "query" : {
        "multi_match" : {
            "query" : "абордажом",
            "type" : "best_fields",
            "fields" : ["word^1", "description"]
        }
    },
    "highlight" : {
        "fields" : {
            "word" : {},
            "description" : {}
            
        }
    }
    
}'

//////////////// Результат (первая строчка)

{
  "took" : 9,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "failed" : 0
  },
  "hits" : {
    "total" : 7,
    "max_score" : 9.229511,
    "hits" : [ {
      "_index" : "dict_search",
      "_type" : "words_search",
      "_id" : "10_126",
      "_score" : 9.229511,
      "_source" : {
        "id" : "126",
        "word" : "абордаж",
        "description" : "<p>АБОРДАЖ (франц. abordage — от bord — борт судна), способ ведения боя  гребными и парусными кораблями (до 19 в.); сцепление атакующего корабля  с  неприятельским для захвата его в рукопашном бою.</p>",
        "dict_id" : 10
      },
      "highlight" : {
        "description" : [ "<p><em>АБОРДАЖ</em> (франц. abordage — от bord — борт судна), способ ведения боя  гребными и парусными" ],
        "word" : [ "<em>абордаж</em>" ]
      }
    }, {
      "_index" : "dict_search",
      "_type" : "words_search",
      "_id" : "14_55",
      "_score" : 9.229511,
      "_source" : {
        "id" : "55",
        "word" : "абордаж",
        "description" : "<p>аборда'ж, аборда'жи, аборда'жа, аборда'жей, аборда'жу, аборда'жам, аборда'ж, аборда'жи, аборда'жем, аборда'жами, аборда'же, аборда'жах</p>",
        "dict_id" : 14
      },
      "highlight" : {
        "word" : [ "<em>абордаж</em>" ]
      }
    },
```


## Полнотекстовый поиск в работе
Создание индекса, добавление данных, поисковые запросы
https://github.com/bezdelnique/elasticsearch-dive-into/blob/master/dict_search.sh


## Предиктивный поиск (Predictive \ Suggest search)
С поиска Google попал на статью [Quick and Dirty Autocomplete with Elasticsearch Completion Suggest](https://qbox.io/blog/quick-and-dirty-autocomplete-with-elasticsearch-completion-suggest). Это не то что нам нужно. Но это полезно почитать если есть необходимость поиска по тегам \ свойствам.

А вот статья из документации ES [Index-Time Search-as-You-Type](https://www.elastic.co/guide/en/elasticsearch/guide/current/_index_time_search_as_you_type.html) - это то что нужно!

Описанный в статье метод индексации хорош для поиска похожих по написанию слов. Как следствие хорош для игнорирования опечаток. Чтобы сделать решение подходящее для продакшена я совместил полнотекстовый поиск и алгоритм edge_gram.

## Конфигурация индекса 
0. За основу взята конфигурация полнотекстового поиска описанная выше;
1. Добавлен анализатор autocomplite;
2. Настройка фильтра autocomplete_filter. Методом тыка подобрано значение 3 для min_gram. Если задавать меньше результаты получаются уж очень вольными.


```json
curl -XGET 'http://localhost:9200/dict/_settings?pretty'
{
  "dict" : {
    "settings" : {
      "index" : {
        "creation_date" : "1492207690727",
        "analysis" : {
          "filter" : {
            "ru_stop" : {
              "type" : "stop",
              "stopwords" : "_russian_"
            },
            "ru_stemmer" : {
              "type" : "stemmer",
              "language" : "russian"
            },
            "autocomplete_filter" : {
              "type" : "edge_ngram",
              "min_gram" : "3",
              "max_gram" : "20"
            }
          },
          "analyzer" : {
            "autocomplete" : {
              "filter" : [ "lowercase", "autocomplete_filter" ],
              "type" : "custom",
              "tokenizer" : "standard"
            },
            "my_fulltext" : {
              "filter" : [ "lowercase", "ru_stop", "ru_stemmer" ],
              "char_filter" : "html_strip",
              "type" : "custom",
              "tokenizer" : "standard"
            }
          }
        },
        "number_of_shards" : "1",
        "number_of_replicas" : "0",
        "uuid" : "kCGGl88WT36ytvRpUfcgXw",
        "version" : {
          "created" : "2040499"
        }
      }
    }
  }
}
```


## Маппинг полей
Тут самое вкусное. Когда собрал этот маппинг - я начал любить ES.

1. Поле word индексируется тремя способами. [multi-fields](https://www.elastic.co/guide/en/elasticsearch/reference/current/multi-fields.html). Прелесть подхода в том, что при добавлении данных писать их нужно в одно поле. При добавлении поля в индекс и ES сам сделает работу по обновлению данных.
    1. _word_ - анализатор autocomplite
    2. _word.raw_ - без анализатора. Значение в индекс попадает "как есть". То как оно описано у меня - это замена type: keyword. Возможно у меня что-то с версией ES, но "прямо" сделать не вышло. [Keyword datatype](https://www.elastic.co/guide/en/elasticsearch/reference/master/keyword.html)
    3. _word.fulltext_ - анализатор полнотекстового поиска. Без изменений от предыдущего примера.

```json
$ curl -XGET 'http://localhost:9200/dict/_mapping?pretty'
{
  "dict" : {
    "mappings" : {
      "words" : {
        "properties" : {
          "dict_id" : {
            "type" : "integer"
          },
          "id" : {
            "type" : "integer"
          },
          "word" : {
            "type" : "string",
            "fields" : {
              "fulltext" : {
                "type" : "string",
                "analyzer" : "my_fulltext"
              },
              "raw" : {
                "type" : "string",
                "boost" : 2.0,
                "index" : "not_analyzed",
                "norms" : {
                  "enabled" : true
                }
              }
            },
            "analyzer" : "autocomplete"
          },
          "word_id" : {
            "type" : "integer"
          }
        }
      }
    }
  }
}
```

## Поисковый запрос по нескольким полям с подсветкой результата
1. По-умолчанию ES выдаёт 10 строчек, просим его вернуть 15
2. Ищем по всем вариантам поля word
    1. На этапе индесации задан boost для полей word.raw и word.fulltext. [Насколько я понимаю этот подход устарел](https://www.elastic.co/guide/en/elasticsearch/reference/current/mapping-boost.html) и нужно использовать [преотеризацию на этапе выполнения запроса](https://www.elastic.co/guide/en/elasticsearch/guide/current/query-time-boosting.html). То как это сделано для word.raw также работает.
3. Сортировка по _score, а затем по word.raw. Сортировка возможна только по полям с типом keyword. В случае если поле неподходящего типа возникает ошибка: [Fielddata is disabled on text fields by default](https://www.elastic.co/guide/en/elasticsearch/reference/current/fielddata.html). Вообще с полями _type: text_ у меня не вышло. Возможно дело в моей версии ES. При этом [в блоге разработчиков](https://www.elastic.co/blog/strings-are-dead-long-live-strings) пишут что за ними будущее и что тип _string_ будет выпелен. 
4. hightlight в текущей реализации работает некорректно. Он подсвечивает слово целиком. Я бы хотел чтобы он подсвечивал вхождение по полю word, которое проиндексировано autocomplite.

```json
curl -XGET 'localhost:9200/dict/_search?pretty' -H 'Content-Type: application/json' -d'
{
    "size" : 15,
    "query" : {
        "multi_match" : {
            "query" : "пира",
            "type" : "best_fields",
            "fields" : ["word.raw^2", "word.fulltext", "word"]
        }
    },
    "sort" : {
        "_score" : "desc",
        "word.raw" : "asc"
    },
    "highlight" : {
        "fields" : {
            "word" : {}
        }
    }
    
}'

//////////////// Результат (первые две строчки)

{
  "took" : 3,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "failed" : 0
  },
  "hits" : {
    "total" : 89,
    "max_score" : null,
    "hits" : [ {
      "_index" : "dict",
      "_type" : "words",
      "_id" : "6470367",
      "_score" : 6.1963563,
      "_source" : {
        "id" : "6470367",
        "word_id" : "41296",
        "word" : "пиразол",
        "dict_id" : "10"
      },
      "highlight" : {
        "word" : [ "<em>пиразол</em>" ]
      },
      "sort" : [ 6.1963563, "пиразол" ]
    }, {
      "_index" : "dict",
      "_type" : "words",
      "_id" : "6470369",
      "_score" : 6.1963563,
      "_source" : {
        "id" : "6470369",
        "word_id" : "41298",
        "word" : "пирамида",
        "dict_id" : "10"
      },
      "highlight" : {
        "word" : [ "<em>пирамида</em>" ]
      },
      "sort" : [ 6.1963563, "пирамида" ]
    },
```

## Предиктивный поиск в работе
Создание индекса, добавление данных, поисковые запросы
https://github.com/bezdelnique/elasticsearch-dive-into/blob/master/dict_suggest.sh


# delete_by_query
[В документации встречается тип запроса delete_by_query](https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-delete-by-query.html)
```(json)
curl -XPOST 'localhost:9200/twitter/_delete_by_query?pretty' -H 'Content-Type: application/json' -d'
{
  "query": { 
    "match": {
      "message": "some message"
    }
  }
}
'
```

1. Для использования этого типа запросов [нужно поставить плагин](https://www.elastic.co/guide/en/elasticsearch/plugins/2.0/plugins-delete-by-query.html). 
2. Обсуждение вопроса [на Stack Overflow](http://stackoverflow.com/questions/23917327/delete-all-documents-from-index-type-without-deleting-type
).



# Вместо эпилога
Рассмотрены варианты Полнотекстового и предективного поиска.

Замечания по содержанию, орфографии и прочие другие [принимаются с удовольствием](https://github.com/bezdelnique/elasticsearch-dive-into/issues).





