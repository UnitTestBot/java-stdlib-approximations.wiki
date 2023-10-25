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
| [HashMap](#ju-HM)<a id="ju-HM"></a>                         |          |           | т. корр. |          |   |
|  HashMap.Entry                                              |          |           | т. корр. |          |   |
|  HashMap.EntryIterator                                      |          |           | т. корр. |          |   |
|  HashMap.EntrySet                                           |          |           | т. корр. |          |   |
|  HashMap.EntrySpliterator                                   |          |           |          |          |   |
|  HashMap.KeyIterator                                        |          |           | т. корр. |          |   |
|  HashMap.KeySet                                             |          |           |          |          |   |
|  HashMap.KeySpliterator                                     |          |           |          |          |   |
|  HashMap.ValueIterator                                      |          |           | т. корр. |          |   |
|  HashMap.Values                                             |          |           | т. корр. |          |   |
|  HashMap.ValueSpliterator                                   |          |           |          |          |   |
|  HashMap.ValueSpliterator                                   |          |           | т. корр. |          |   |
| [HashSet](#ju-HS)<a id="ju-HS"></a>                         |          |           | т. корр. | частично | + |
|  HashSet.Iterator                                           |          |           | т. корр. |          | + |
|  HashSet.Spliterator                                        |          |           | т. корр. |          | + | 
| [LinkedHashSet](#ju-LHS)<a id="ju-LHS"></a>                 |          |           | т. корр. |          |   |
|  LinkedHashSet.Iterator                                     |          |           | т. корр. |          |   |
|  LinkedHashSet.Spliterator                                  |          |           | +        |          |   |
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
|  DoubleStream.Spliterator                                   |          | ревью     | +        |          |   |
| [IntStream](#jus-IS)<a id="jus-IS"></a>                     |          | тесты     | +        |          |   |
|  IntStream.Iterator                                         |          | тесты     | +        |          |   |
|  IntStream.Spliterator                                      |          | ревью     | +        |          |   |
| [LongStream](#jus-LS)<a id="jus-LS"></a>                    |          | тесты     | +        |          |   |
|  LongStream.Iterator                                        |          | тесты     | +        |          |   |
|  LongStream.Spliterator                                     |          | ревью     | +        |          |   |
| [Stream](#jus-S)<a id="jus-S"></a>                          |          | тесты     | +        |          |   |
|  Stream.Iterator                                            |          | тесты     | +        |          |   |
|  Stream.Spliterator                                         |          | ревью     | +        |          |   |

### Пакет java.util.zip.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [CRC32](#juz-CRC32)<a id="juz-CRC32"></a>                   |          |           | +        | +        | + |

### Пакет java.security.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [SecureRandom](#js-SR)<a id="js-SR"></a>                    | частично |           |          |          |   |

