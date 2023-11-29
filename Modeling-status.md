##  Статус аппроксимации классов стандартной библиотеки


### Пакет java.lang.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [AutoCloseable    ](#jl-AC)<a   id="jl-AC"></a>             |          |           | частично |          | + |
| [Double           ](#jl-D)<a    id="jl-D"></a>              |          | ревью     | частично |          | + |
| [Float            ](#jl-F)<a    id="jl-F"></a>              |          | ревью     | частично | частично | + |
| [Integer          ](#jl-I)<a    id="jl-I"></a>              | частично | ревью     | частично | частично | + |
| [Object           ](#jl-O)<a    id="jl-O"></a>              |          |           | частично |          | + |
| [SecurityManager  ](#jl-SM)<a   id="jl-SM"></a>             |          | ревью     | частично |          | + |
| [StringBuffer     ](#jl-SB)<a   id="jl-SB"></a>             |          | коррекция | +        | +        | + |
| [StringBuilder    ](#jl-SB1)<a  id="jl-SB1"></a>            |          |           | т. корр. |          | + |
| [System           ](#jl-S)<a    id="jl-S"></a>              | частично | ревью     | частично | частично | + |
| [Throwable        ](#jl-T)<a    id="jl-T"></a>              |          |           | частично |          | + |


### Пакет java.nio.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [DirectByteBuffer](#jni-DBB)<a id="jni-DBB"></a>            |          | +         |          |          |   |


### Пакет java.security.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [SecureRandom](#js-SR)<a id="js-SR"></a>                    | +        |           | +        |          | + |


### Пакет java.util.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [ArrayList](#ju-AL)<a id="ju-AL"></a>                       |          | ревью     | +        | частично | + |
|  ArrayList.ListIterator                                     |          |           | +        |          | + |
|  ArrayList.Spliterator                                      |          | ревью     | т. корр. | +        | + |
|  ArrayList.SubList                                          |          | ревью     | т. корр. |          | + |
|  ArrayList.SubList.ListIterator                             |          | ревью     | т. корр. |          | + |
|  ArrayList.SubList.Spliterator                              |          | ревью     | т. корр. |          | + |
| [HashMap](#ju-HM)<a id="ju-HM"></a>                         |          | коррекция | т. корр. |          |   |
|  HashMap.Entry                                              |          | коррекция | т. корр. |          |   |
|  HashMap.EntryIterator                                      |          | коррекция | т. корр. |          |   |
|  HashMap.EntrySet                                           |          | коррекция | т. корр. |          |   |
|  HashMap.EntrySpliterator                                   |          |           |          |          |   |
|  HashMap.KeyIterator                                        |          | коррекция | т. корр. |          |   |
|  HashMap.KeySet                                             |          |           |          |          |   |
|  HashMap.KeySpliterator                                     |          |           |          |          |   |
|  HashMap.ValueIterator                                      |          | коррекция | т. корр. |          |   |
|  HashMap.Values                                             |          | коррекция | т. корр. |          |   |
|  HashMap.ValueSpliterator                                   |          |           |          |          |   |
|  HashMap.ValueSpliterator                                   |          | коррекция | т. корр. |          |   |
| [HashSet](#ju-HS)<a id="ju-HS"></a>                         |          | +         | т. корр. | частично | + |
|  HashSet.Iterator                                           |          |           | т. корр. |          | + |
|  HashSet.Spliterator                                        |          |           | т. корр. |          | + | 
| [LinkedHashSet](#ju-LHS)<a id="ju-LHS"></a>                 |          | +         | т. корр. |          | + |
|  LinkedHashSet.Iterator                                     |          |           | т. корр. |          | + |
|  LinkedHashSet.Spliterator                                  |          |           | т. корр. |          | + |
| [LinkedList](#ju-LL)<a id="ju-LL"></a>                      |          | ревью     | +        |          | + |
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


### Пакет java.util.concurrent.atomic.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [AtomicBoolean](#juca-AB)<a id="#juca-AB"></a>              |          | ревью     | +        |          | + |
| [AtomicInteger](#juca-AI)<a id="#juca-AI"></a>              |          | ревью     | +        |          | + |
| [AtomicLong](#juca-AL)<a id="#juca-AL"></a>                 |          | ревью     | +        |          | + |
| [AtomicReference](#juca-AR)<a id="#juca-AR"></a>            |          | ревью     | +        |          | + |


### Пакет java.util.stream.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [DoubleStream](#jus-DS)<a id="jus-DS"></a>                  |          | тесты     | +        |          | + |
|  DoubleStream.Iterator                                      |          | тесты     | +        |          | + |
|  DoubleStream.Spliterator                                   |          |           | +        |          | + |
| [IntStream](#jus-IS)<a id="jus-IS"></a>                     |          | тесты     | +        |          | + |
|  IntStream.Iterator                                         |          | тесты     | +        |          | + |
|  IntStream.Spliterator                                      |          |           | +        |          | + |
| [LongStream](#jus-LS)<a id="jus-LS"></a>                    |          | тесты     | +        |          | + |
|  LongStream.Iterator                                        |          | тесты     | +        |          | + |
|  LongStream.Spliterator                                     |          |           | +        |          | + |
| [Stream](#jus-S)<a id="jus-S"></a>                          |          | тесты     | +        |          | + |
|  Stream.Iterator                                            |          | тесты     | +        |          | + |
|  Stream.Spliterator                                         |          |           | +        |          | + |


### Пакет java.util.zip.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [CRC32](#juz-CRC32)<a id="juz-CRC32"></a>                   |          |           | т. корр. | +        | + |

