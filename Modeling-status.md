##  Статус аппроксимации классов стандартной библиотеки

### Пакет java.lang.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [AutoCloseable    ](#jl-AC)<a   id="jl-AC"></a>             |          |           | частично |          | + |
| [Integer          ](#jl-I)<a    id="jl-I"></a>              | частично |           | частично |          | + |
| [Object           ](#jl-O)<a    id="jl-O"></a>              |          |           | частично |          | + |
| [SecurityManager  ](#jl-SM)<a   id="jl-SM"></a>             |          | +         | частично |          | + |
| [StringBuffer     ](#jl-SB)<a   id="jl-SB"></a>             |          | коррекция | +        | +        | + |
| [StringBuilder    ](#jl-SB1)<a  id="jl-SB1"></a>            |          |           | +        |          | + |
| [System           ](#jl-S)<a    id="jl-S"></a>              | частично | +         |          |          |   |
| [Throwable        ](#jl-T)<a    id="jl-T"></a>              |          |           | частично |          | + |

### Пакет java.util.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [ArrayList](#ju-AL)<a id="ju-AL"></a>                       |          |           | +        | частично | + |
|  ArrayList.ListIterator                                     |          |           | +        |          | + |
|  ArrayList.Spliterator                                      |          |           | +        | +        | + |
|  ArrayList.SubList                                          |          |           | +        |          | + |
|  ArrayList.SubList.ListIterator                             |          |           | +        |          | + |
|  ArrayList.SubList.Spliterator                              |          |           | +        |          | + |
| [HashMap](#ju-HM)<a id="ju-HM"></a>                         |          | коррекция | +        |          |   |
|  HashMap.Entry                                              |          | коррекция | +        |          |   |
|  HashMap.EntryIterator                                      |          | коррекция | +        |          |   |
|  HashMap.EntrySet                                           |          | коррекция | +        |          |   |
|  HashMap.EntrySpliterator                                   |          |           |          |          |   |
|  HashMap.KeyIterator                                        |          | коррекция | +        |          |   |
|  HashMap.KeySet                                             |          |           |          |          |   |
|  HashMap.KeySpliterator                                     |          |           |          |          |   |
|  HashMap.ValueIterator                                      |          | коррекция | +        |          |   |
|  HashMap.Values                                             |          | коррекция | +        |          |   |
|  HashMap.ValueSpliterator                                   |          |           |          |          |   |
|  HashMap.ValueSpliterator                                   |          | коррекция | +        |          |   |
| [HashSet](#ju-HS)<a id="ju-HS"></a>                         |          |           | +        | частично | + |
|  HashSet.Iterator                                           |          |           | +        |          | + |
|  HashSet.Spliterator                                        |          |           | +        |          | + | 
| [LinkedHashSet](#ju-LHS)<a id="ju-LHS"></a>                 |          | ревью     | +        |          |   |
|  LinkedHashSet.Iterator                                     |          | ревью     | +        |          |   |
|  LinkedHashSet.Spliterator                                  |          | ревью     | +        |          |   |
| [LinkedList](#ju-LL)<a id="ju-LL"></a>                      |          |           | +        |          | + |
|  LinkedList.Iterator                                        |          | +         | частично |          |   |
|  LinkedList.Spliterator                                     |          | +         | частично |          |   |
|  LinkedList.SubList                                         |          | +         |          |          |   |
|  LinkedList.SubList.Iterator                                |          | +         |          |          |   |
|  LinkedList.SubList.Spliterator                             |          | +         |          |          |   |
| [List](#ju-L)<a id="ju-L"></a>                              |          |           | +        |          | + |
| [Optional](#ju-O)<a id="ju-O"></a>                          |          |           | +        |          | + |
| [OptionalDouble](#ju-OD)<a id="ju-OD"></a>                  |          |           | +        | частично | + |
| [OptionalInt](#ju-OI)<a id="ju-OI"></a>                     |          |           | +        |          | + |
| [OptionalLong](#ju-OL)<a id="ju-OL"></a>                    |          |           | +        |          | + |
| [Random](#ju-R)<a id="ju-R"></a>                            |          |           | +        |          | + |

### Пакет java.util.stream.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [DoubleStream](#jus-DS)<a id="jus-DS"></a>                  |          | тесты     | +        |          |   |
|  DoubleStream.Iterator                                      |          | тесты     | +        |          |   |
|  DoubleStream.Spliterator                                   |          |           |          |          |   |
| [IntStream](#jus-IS)<a id="jus-IS"></a>                     |          | тесты     | +        |          |   |
|  IntStream.Iterator                                         |          | тесты     | +        |          |   |
|  IntStream.Spliterator                                      |          |           |          |          |   |
| [LongStream](#jus-LS)<a id="jus-LS"></a>                    |          | тесты     | +        |          |   |
|  LongStream.Iterator                                        |          | тесты     | +        |          |   |
|  LongStream.Spliterator                                     |          |           |          |          |   |
| [Stream](#jus-S)<a id="jus-S"></a>                          |          | тесты     | +        |          |   |
|  Stream.Iterator                                            |          | тесты     | +        |          |   |
|  Stream.Spliterator                                         |          |           |          |          |   |

### Пакет java.util.zip.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [CRC32](#juz-CRC32)<a id="juz-CRC32"></a>                   |          |           | +        |          |   |

### Пакет java.security.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [SecureRandom](#js-SR)<a id="js-SR"></a>                    | частично |           |          |          |   |

