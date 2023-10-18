##  Статус аппроксимации классов стандартной библиотеки

### Пакет java.lang.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [AutoCloseable](#java.lang.AutoCloseable)          |          |           | частично |          | + |
| [Integer](#java.lang.Integer)                      | частично |           | частично |          | + |
| [Object](#java.lang.Object)                        |          |           | частично |          | + |
| [SecurityManager](#java.lang.SecurityManager)      |          | +         | частично |          | + |
| [StringBuffer](#java.lang.StringBuffer)            |          | коррекция | +        | +        | + |
| [StringBuilder](#java.lang.StringBuilder)          |          |           | +        |          | + |
| [System](#java.lang.System)                        | частично | +         |          |          |   |
| [Throwable](#java.lang.Throwable)                  |          |           | частично |          | + |

### Пакет java.util.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [ArrayList](#java.util.ArrayList)                  |          |           | +        | частично | + |
|  ArrayList.ListIterator                            |          |           | +        |          | + |
|  ArrayList.Spliterator                             |          |           | +        | +        | + |
|  ArrayList.SubList                                 |          |           | +        |          | + |
|  ArrayList.SubList.ListIterator                    |          |           | +        |          | + |
|  ArrayList.SubList.Spliterator                     |          |           | +        |          | + |
| [HashMap](#java.util.HashMap)                      |          | коррекция | +        |          |   |
|  HashMap.Entry                                     |          | коррекция | +        |          |   |
|  HashMap.EntryIterator                             |          | коррекция | +        |          |   |
|  HashMap.EntrySet                                  |          | коррекция | +        |          |   |
|  HashMap.EntrySpliterator                          |          |           |          |          |   |
|  HashMap.KeyIterator                               |          | коррекция | +        |          |   |
|  HashMap.KeySet                                    |          |           |          |          |   |
|  HashMap.KeySpliterator                            |          |           |          |          |   |
|  HashMap.ValueIterator                             |          | коррекция | +        |          |   |
|  HashMap.Values                                    |          | коррекция | +        |          |   |
|  HashMap.ValueSpliterator                          |          |           |          |          |   |
|  HashMap.ValueSpliterator                          |          | коррекция | +        |          |   |
| [HashSet](#java.util.HashSet)                      |          |           | +        |          | + |
|  HashSet.Iterator                                  |          |           | +        |          | + |
|  HashSet.Spliterator                               |          |           | +        |          | + | 
| [LinkedHashSet](#java.util.LinkedHashSet)          |          | ревью     | +        |          |   |
|  LinkedHashSet.Iterator                            |          | ревью     | +        |          |   |
|  LinkedHashSet.Spliterator                         |          | ревью     | +        |          |   |
| [LinkedList](#java.util.LinkedList)                |          |           | +        |          | + |
|  LinkedList.Iterator                               |          | +         | частично |          |   |
|  LinkedList.Spliterator                            |          | +         | частично |          |   |
|  LinkedList.SubList                                |          | +         |          |          |   |
|  LinkedList.SubList.Iterator                       |          | +         |          |          |   |
|  LinkedList.SubList.Spliterator                    |          | +         |          |          |   |
| [List](#java.util.List)                            |          |           | +        |          | + |
| [Optional](#java.util.Optional)                    |          |           | +        |          | + |
| [OptionalDouble](#java.util.OptionalDouble)        |          |           | +        | частично | + |
| [OptionalInt](#java.util.OptionalInt)              |          |           | +        |          | + |
| [OptionalLong](#java.util.OptionalLong)            |          |           | +        |          | + |
| [Random](#java.util.Random)                        |          |           | +        |          | + |

### Пакет java.util.stream.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [DoubleStream](#java.util.stream.DoubleStream)     |          | ревью     | +        |          |   |
|  DoubleStream.Iterator                             |          | ревью     | +        |          |   |
| [IntStream](#java.util.stream.IntStream)           |          | ревью     | +        |          |   |
|  IntStream.Iterator                                |          | ревью     | +        |          |   |
| [LongStream](#java.util.stream.LongStream)         |          | ревью     | +        |          |   |
|  LongStream.Iterator                               |          | ревью     | +        |          |   |
| [Stream](#java.util.stream.Stream)                 |          | тесты     | +        |          |   |
|  Stream.Iterator                                   |          | тесты     | +        |          |   |

### Пакет java.util.zip.*

| Класс  | Запрошен | В работе | Реализовано | Тесты | Отдано |
| ------ | -------- | -------- | ----------- | ----- | ------ |
| [CRC32](#java.util.zip.CRC32)                      |          | +         | частично |          |   |

