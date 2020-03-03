## Каналы
Канал - нечто, что объединяет в себе inputstream и outputstream. (т.е. двунаправленные).

Бывают:
* асинхронные
* неблокирующие

Примеры:
* FileChannel
* DatagramChannel
* Socketchannel
* ServerSocetChannel

Каналы оперируют буферами. Читают из буфера и пишут в буфер.

## Буфер

Некоторая обертка над массивом или блок данных, в который можно писать данные и считывать.

Наследники класса Buffer:
* ByteBuffer
* CharBuffer
...

### Внутренне устройство

* position
* limit - до куда может расти position
* capacity - стоит в последней ячейке массива

Операции:
* flip() - перевод буфера из режима записи в режим чтения
* compact()/clear() - перевод буфера из режима чтения в режим записи

Получение буфера:
`ByteBuffer b = ByteBuffer.allocate(42);`

Запись данных из канала в буфер:
`int bytes = channel.read(buf);`
`buf.put(127);`

Чтение из буфера:
`int bytes = channel.write(buf);`
`byte b = buf.get();`

Scattering/Gethering - можно делать, если сообщение делится на две части фиксированного размера.
