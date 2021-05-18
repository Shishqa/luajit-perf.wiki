[О perf](https://events.static.linuxfound.org/sites/events/files/lcjp13_takata.pdf)

[Описание формата данных perf record](https://openlab-mu-internal.web.cern.ch/03_Documents/3_Technical_Documents/Technical_Reports/2011/Urs_Fassler_report.pdf)

[Perf examples](http://www.brendangregg.com/perf.html)

[Пример завязки perf на jvm](https://github.com/jvm-profiling-tools/perf-map-agent)

[Спецификация jitdump](https://elixir.bootlin.com/linux/v4.10/source/tools/perf/Documentation/jitdump-specification.txt)

Можно не писать заново свой callback, достаточно модифицироваь существующий (src/jit_lib.c:jit_profile_callback)

### Выводим perf.data красиво:
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/52b54d46-bfd9-4944-b9ca-cae727116396/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210518%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210518T082228Z&X-Amz-Expires=86400&X-Amz-Signature=8fa5f31f6dc0fe8eeb8459e0bbcbb4c708451222614af34603208b1ff1df3863&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

```
$ perf record -F 99 -g ./my_app 
$ perf report --stdio --no-children -n -g folded,0,caller,count -s comm | \                                                                        luajit/git/tarantool 
    awk '/^ / { comm = $3 } /^[0-9]/ { print comm ";" $2, $1 }' | flamegraph.pl > report.svg
```

##  К чему стремимся
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/dfae518b-cb3e-47f4-b19d-bf5ad221a45a/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210518%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210518T082317Z&X-Amz-Expires=86400&X-Amz-Signature=da0ec4fd51f5be59164109f0e32e78b972fc544874e54dfe18b8f0764eed379e&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)