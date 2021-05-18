## Ссылки
Поверхностно, но понятно: [тык](https://www.youtube.com/watch?v=Q3r9IWYDGsc&ab_channel=InnopolisCity)

Глубокий разбор: [тык](https://www.youtube.com/watch?v=EaLboOUG9VQ&feature=youtu.be&ab_channel=softdevteamuk)

# Архитектура LuaJIT
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/4e19f2b9-c0bc-45bc-9238-f4d73a64cc9a/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210518%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210518T075450Z&X-Amz-Expires=86400&X-Amz-Signature=575df1dd66685eb7527280894394ded88800357710123ed2e54d4cbc7cff628f&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

## Фронтенд
Тут все довольно просто, дробим текст программы на лексемы и парсим их ([сурсы](https://github.com/tarantool/luajit/blob/tarantool/src/lj_parse.c))

## Рантайм
- Получаем от парсера массив опкодов. Размер одной операции — 32 бита. Для диспетчеризации опкодов используется таблица dispatch, в которую пишутся указатели на соответствующие обработчики
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/78699a94-f55f-4a46-b5d8-b81ff60e826d/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210518%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210518T081341Z&X-Amz-Expires=86400&X-Amz-Signature=0175d4e6399be775557702190433a3e0c78bbd579f1f710e528d176c8dbbd0de&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
- Информация хранится в виртуальном стеке. Размер ячейки памяти — 64 бита
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/c20b982a-9437-4b5c-af9c-a8223bd7a56b/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210518%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210518T081425Z&X-Amz-Expires=86400&X-Amz-Signature=3d6312972e495842200c19820c21dd1ea0bfe56867af28eb456bd438bb569f32&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
- Для хранения значений используется Nan-tagging: все числа имеют тип double. Если в ячейке лежит не Nan, значит, там лежит число. Иначе, запись числа начинается с 0xFFF. В  простом случае память делится пополам. В первую половину, рядом с FFF запишется тег типа, а во вторую половину — значение.
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8e79601b-cefb-44ba-b6d1-db0c911a65fc/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210518%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210518T081451Z&X-Amz-Expires=86400&X-Amz-Signature=2ec69b0f3401723907dfbb7bf5c2212dc3ad2bea3795261725164f7274bfc7cc&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
- У такого подхода есть существенный минус — мы не сможем поддерживать 64-битные указатели. В форке LuaVela эту проблему решили, расширив TValue до 128 бит. В современной версии LuaJIT 2.1 используется [LG_GC64](https://youtu.be/ZeaDk9ElKws)

[Как работает stack unwinding](https://github.com/raptorjit/raptorjit/issues/110)

[Интерпретатор байт-кода](https://github.com/tarantool/luajit/blob/tarantool/src/vm_x86.dasc)

## JIT
Рантайм поддерживает hot-counting для инструкций определённого вида (FORI, FORL, LOOP, FUNCF ...), уменьшая соответствующий счетчик на определённое значение при каждом исполнении. Если счетчик обращается в нуль, машина переходит в режим записи трассы. 

Трасса записывается сначала в SSA IR представлении. Такое представление позволяет оптимизировать код на следующем проходе. 

После того, как код оптимизирован, трасса переводится в машинный код.
Каждая трасса линейна, в ней нет условных ветвлений. Если какое-то условие не выполнено, мы выходим с трассы, восстанавливаем состояние вм по контексту в трассе, продолжаем исполнение.

[Немного о трассирующих JIT-компиляторах](https://cds.cern.ch/record/2692915/files/CERN-THESIS-2019-152.pdf?version=1)


