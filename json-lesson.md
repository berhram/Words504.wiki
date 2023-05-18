```json
/* на каждый урок отдельный файл*/
{
  /* цитата урока */
  "quote": {
    /* цитата может состоять из нескольких предложений, поэтому массив объектов sentence */
    "value": [
      /* объект sentence : представление предложения (фразы) со списком слов в нем */
      {
        /* визуальное отображение */
        "ui": "All words",
        /* массив слов в предложении */
        "words": [
          {
            /* визуальное отображение */
            "ui": "All",
            /* позиция первой буквы слова в предложении*/
            "index": 0,
            /* словарная форма слова для перевода */
            "dictionaryForm": "all"
          },
          {
            "ui": "words",
            "index": 5,
            "dictionaryForm": "word"
          }
        ]
      }
    ],
    /* автор цитаты, строка(переводить не требуется)*/
    "author": "String"
  },
  /* слова изучаемые в уроке */
  "wordsToLearn": [
    {
      /* словарная форма слова */
      "id": "word",
      /* значение слова, может быть несколько поэтому массив sentences */
      "definitions": [
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        },
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        }
      ],
      /* примеры к словам урока */
      "examples": [
        /* массив из 3-х объектов sentence */
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        },
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        }
      ]
    },
    {
      /* словарная форма слова */
      "id": "word",
      /* значения слова, может быть несколько поэтому массив sentences */
      "definitions": [
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        },
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        }
      ],
      /* примеры к словам урока */
      "examples": [
        /* массив из 3-х объектов sentence на каждое слово */
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        },
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        },
        {
          "ui": "abandon desert",
          "words": [
            {
              "ui": "abandon",
              "index": 0,
              "dictionaryForm": "to abandon"
            },
            {
              "ui": "desert",
              "index": 8,
              "dictionaryForm": "desert"
            }
          ]
        }
      ]
    }
  ],
  /* Текст урока*/
  "text": {
    /* Заголовок типа sentence*/
    "title": {
      "ui": "title title",
      "words": [
        {
          "ui": "title",
          "index": 0,
          "dictionaryForm": "title"
        },
        {
          "ui": "title",
          "index": 7,
          "dictionaryForm": "title"
        }
      ]
    },
    /* массив предложений из текста типа sentence*/
    "sentences": [
      {
        "ui": "Some sentence",
        "words": [
          {
            "ui": "Some",
            "index": 0,
            "dictionaryForm": "some"
          },
          {
            "ui": "sentence",
            "index": 8,
            "dictionaryForm": "sentence"
          }
        ]
      }
    ]
  },
  /* массив упражнений текущего урока */
  "exercises": [
    {
      /* тип упражнения enum {fillBlank, Word_Detective, Synonym_Search, Opposites, Choose_Correct_Word, Matching, True_False, Letter of Complaint}*/
      "type": "fillBlank",
      "items": [
        {
          /* фраза или слово с которым надо произвести какие-то действия, в зависимости от типа упражнения */
          "question": {
            /* blank заменяем на кастомную вьюшку на ui(___)*/
            "ui": "Fill blank word",
            "words": [
              {
                "ui": "Fill",
                "index": 0,
                "dictionaryForm": "fill"
              },
              {
                "ui": "blank",
                "index": 6,
                "dictionaryForm": "blank"
              },
              {
                "ui": "word",
                "index": 12,
                "dictionaryForm": "word"
              }
            ]
          },
          /* может быть один правильный ответ или несколько, например для типа Letter of Complaint. Для fillBlank здесь указывается слово, которое надо заменить на ui ___*/
          "correctAnswerId": [
            "blank"
          ],
          /* варианты ответа типа массив sentense, т.к. может быть одно слово или фраза, пустой для типа fillBlank варианты брать из wordsToLearn */
          "answers": [
            {
              "ui": "answer",
              "words": [
                {
                  "ui": "answer",
                  "index": 0,
                  "dictionaryForm": "answer"
                }
              ]
            }
          ]
        }
      ]
    },
    {
      "type": "opposites",
      /* для типов упражнений с колонками Synonym_Search, Opposites, Matching значения из левой колоки находится itms - question, правая в первом item - anwsers */
      "items": [
        {
          /* первое значение левой колонки  sentense type т.к. может быть как слово так и фраза*/
          "question": {
            "ui": "word",
            "words": [
              {
                "ui": "word",
                "index": 0,
                "dictionaryForm": "word"
              }
            ]
          },
          "correctAnswerId": [
            "word"
          ],
          /* для типов упражнений с колонками Synonym_Search, Opposites, Matching левая колока находится question, правая в первом элементе items - anwsers */
          "answers": [
            /* массив значения для правой колонки */
            {
              "ui": "answer",
              "words": [
                {
                  "ui": "answer",
                  "index": 0,
                  "dictionaryForm": "answer"
                }
              ]
            }
          ]
        },
        {
          /* второе значение левой колонки  sentense type т.к. может быть как слово так и фраза */
          "question": {
            "ui": "word",
            "words": [
              {
                "ui": "word",
                "index": 0,
                "dictionaryForm": "word"
              }
            ]
          },
          "correctAnswerId": [
            "word"
          ],
          /*пустой для типов с колонками, т.к. все значения правой колонки находятся в первой item - answers */
          "answers": []
        }
      ]
    },
    {
      /* тип упражнения enum {fillBlank, Word_Detective, Synonym_Search, Opposites, Choose_Correct_Word, Matching, True_False, Letter of Complaint}*/
      "type": "trueFalse",
      /* для типов упражнений trueFalse в correctAnswerId "true" или "false" */
      "items": [
        {
          /*sentense type т.к. может быть как слово так и фраза*/
          "question": {
            "ui": "word",
            "words": [
              {
                "ui": "word",
                "index": 0,
                "dictionaryForm": "word"
              }
            ]
          },
          "correctAnswerId": [
            "true"
          ],
          /* пустой для типов упражнений trueFalse */
          "answers": []
        }
      ]
    }
  ]
}

```