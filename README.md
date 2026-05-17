# Домашнее задание к лабораторной работе №1
В рамках выполнения данной лабораторной работы мною были выполнены команды из tutorial с некоторыми изменениями:
1) Была скачана библиотека boost с помощью wget:
```bash
$ cd ~
$ wget https://sourceforge.net/projects/boost/files/boost/1.69.0/boost_1_69_0.tar.gz

2026-05-17 21:18:08 (1,28 MB/s) - «boost_1_69_0.tar.gz» сохранён [111710205/111710205]
```
2) Разархивировала скачанный файл в директорию ~/boost_1_69_0, файл распакован в папку boost_1_69_0
```bash
$ tar -xf boost_1_69_0.tar.gz
```
3) Подсчитано количество файлов НЕ включая вложенные директории:
```bash
$ find . -maxdepth 1 -type f | wc -l
12
```
4) Подсчитано количество файлов ВКЛЮЧАЯ вложенные директории:
```bash
$ find . -type f | wc -l
61191
```
5.1) Подсчитано количество заголовочных файлов (.hpp, .h):
```bash
$ find . -type f \( -name "*.hpp" -o -name "*.h" \) | wc -l
15208
```
5.2) Подсчитаем количество файлов .cpp:
```bash
$ find . -type f -name "*.cpp" | wc -l
13774
```
5.3) Подсчитано количество остальных файлов:
```bash
$ find . -type f -not -name "*.hpp" -not -name "*.h" -not -name "*.cpp" | wc -l
32209
```
6) Нашла полный путь до файла any.hpp:
```bash
$ find ~/boost_1_69_0 -name "any.hpp"
/home/ksu/boost_1_69_0/boost/xpressive/detail/utility/any.hpp
/home/ksu/boost_1_69_0/boost/fusion/algorithm/query/any.hpp
/home/ksu/boost_1_69_0/boost/fusion/algorithm/query/detail/any.hpp
/home/ksu/boost_1_69_0/boost/fusion/include/any.hpp
/home/ksu/boost_1_69_0/boost/type_erasure/any.hpp
/home/ksu/boost_1_69_0/boost/hana/fwd/any.hpp
/home/ksu/boost_1_69_0/boost/hana/any.hpp
/home/ksu/boost_1_69_0/boost/proto/detail/any.hpp
/home/ksu/boost_1_69_0/boost/any.hpp
/home/ksu/boost_1_69_0/boost/spirit/home/support/algorithm/any.hpp
```
7) Выведены все файлы, где упоминается последовательность boost::asio: (внизу представлена только часть файлов, так как их много)
```bash
$ grep -r "boost::asio" --include="*.hpp" --include="*.cpp" --include="*.h" ~/boost_1_69_0 | cut -d: -f1 | sort -u
/home/ksu/boost_1_69_0/boost/asio/async_result.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_datagram_socket.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_deadline_timer.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_io_object.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_raw_socket.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_seq_packet_socket.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_serial_port.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_signal_set.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_socket_acceptor.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_socket.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_socket_iostream.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_socket_streambuf.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_streambuf.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_stream_socket.hpp
/home/ksu/boost_1_69_0/boost/asio/basic_waitable_timer.hpp
/home/ksu/boost_1_69_0/boost/asio/buffered_read_stream.hpp
/home/ksu/boost_1_69_0/boost/asio/buffered_stream.hpp
/home/ksu/boost_1_69_0/boost/asio/buffered_write_stream.hpp
/home/ksu/boost_1_69_0/boost/asio/buffer.hpp
/home/ksu/boost_1_69_0/boost/asio/buffers_iterator.hpp
/home/ksu/boost_1_69_0/boost/asio/completion_condition.hpp
/home/ksu/boost_1_69_0/boost/asio/connect.hpp
/home/ksu/boost_1_69_0/boost/asio/coroutine.hpp
/home/ksu/boost_1_69_0/boost/asio/datagram_socket_service.hpp
/home/ksu/boost_1_69_0/boost/asio/deadline_timer_service.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/buffered_stream_storage.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/buffer_sequence_adapter.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/completion_handler.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/conditionally_enabled_event.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/conditionally_enabled_mutex.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/consuming_buffers.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/deadline_timer_service.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/descriptor_ops.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/descriptor_read_op.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/descriptor_write_op.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/dev_poll_reactor.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/epoll_reactor.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/handler_alloc_helpers.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/handler_cont_helpers.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/handler_invoke_helpers.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/handler_tracking.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/handler_type_requirements.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/impl/dev_poll_reactor.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/impl/select_reactor.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/impl/strand_service.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/impl/win_iocp_io_context.hpp
/home/ksu/boost_1_69_0/boost/asio/detail/impl/winrt_timer_scheduler.hpp
```
8) Скомпилирован boost:
```bash
cd ~/boost_1_69_0
```
Перед этим собран инструмент b2 (bjam):
```bash
$ ./bootstrap.sh --prefix=~/boost-build
Building Boost.Build engine with toolset gcc... tools/build/src/engine/bin.linuxx86_64/b2
Unicode/ICU support for Boost.Regex?... not found.
Backing up existing Boost.Build configuration in project-config.jam.1
Generating Boost.Build configuration in project-config.jam...

Bootstrapping is done. To build, run:

    ./b2

To adjust configuration, edit 'project-config.jam'.
Further information:

   - Command line help:
     ./b2 --help

   - Getting started guide:
     http://www.boost.org/more/getting_started/unix-variants.html

   - Boost.Build documentation:
     http://www.boost.org/build/doc/html/index.html

```
И запущена ускоренная сборка только нужных библиотек:
```bash
$ ./b2 --with-system --with-filesystem --with-thread --with-date_time
Performing configuration checks

    - default address-model    : 64-bit (cached)
    - default architecture     : x86 (cached)

Building the Boost C++ Libraries.


    - lockfree boost::atomic_flag : yes (cached)

Component configuration:

    - atomic                   : not building
    - chrono                   : not building
    - container                : not building
    - context                  : not building
    - contract                 : not building
    - coroutine                : not building
    - date_time                : building
    - exception                : not building
    - fiber                    : not building
    - filesystem               : building
    - graph                    : not building
    - graph_parallel           : not building
    - iostreams                : not building
    - locale                   : not building
    - log                      : not building
    - math                     : not building
    - mpi                      : not building
    - program_options          : not building
    - python                   : not building
    - random                   : not building
    - regex                    : not building
    - serialization            : not building
    - stacktrace               : not building
    - system                   : building
    - test                     : not building
    - thread                   : building
    - timer                    : not building
    - type_erasure             : not building
    - wave                     : not building
.......
```
9) Перенесены все скомпилированные статические библиотеки в директорию ~/boost-libs:
```bash
$ mkdir -p ~/boost-libs
$ find ~/boost_1_69_0/stage/lib -name "*.a" -exec cp {} ~/boost-libs/ \;
```
10) Подсчитала, сколько дискового пространства занимает каждый файл:
```bash
$ cd ~/boost-libs
$ du -ah ~/boost-libs/*.a
4,0K    /home/ksu/boost-libs/libboost_atomic.a
232K    /home/ksu/boost-libs/libboost_chrono.a
152K    /home/ksu/boost-libs/libboost_container.a
20K     /home/ksu/boost-libs/libboost_context.a
320K    /home/ksu/boost-libs/libboost_contract.a
152K    /home/ksu/boost-libs/libboost_date_time.a
4,0K    /home/ksu/boost-libs/libboost_exception.a
232K    /home/ksu/boost-libs/libboost_fiber.a
400K    /home/ksu/boost-libs/libboost_filesystem.a
824K    /home/ksu/boost-libs/libboost_graph.a
164K    /home/ksu/boost-libs/libboost_iostreams.a
2,0M    /home/ksu/boost-libs/libboost_locale.a
208K    /home/ksu/boost-libs/libboost_prg_exec_monitor.a
1,5M    /home/ksu/boost-libs/libboost_program_options.a
80K     /home/ksu/boost-libs/libboost_random.a
2,7M    /home/ksu/boost-libs/libboost_regex.a
1,2M    /home/ksu/boost-libs/libboost_serialization.a
36K     /home/ksu/boost-libs/libboost_stacktrace_addr2line.a
20K     /home/ksu/boost-libs/libboost_stacktrace_backtrace.a
16K     /home/ksu/boost-libs/libboost_stacktrace_basic.a
4,0K    /home/ksu/boost-libs/libboost_stacktrace_noop.a
4,0K    /home/ksu/boost-libs/libboost_system.a
2,2M    /home/ksu/boost-libs/libboost_test_exec_monitor.a
52K     /home/ksu/boost-libs/libboost_timer.a
2,2M    /home/ksu/boost-libs/libboost_unit_test_framework.a
4,5M    /home/ksu/boost-libs/libboost_wave.a
776K    /home/ksu/boost-libs/libboost_wserialization.a
```
11) Найдены топ-10 самых "тяжёлых" файлов:
```bash
$  du -ah ~/boost-libs/*.a | sort -rh | head -10
4,5M    /home/ksu/boost-libs/libboost_wave.a
2,7M    /home/ksu/boost-libs/libboost_regex.a
2,2M    /home/ksu/boost-libs/libboost_unit_test_framework.a
2,2M    /home/ksu/boost-libs/libboost_test_exec_monitor.a
2,0M    /home/ksu/boost-libs/libboost_locale.a
1,5M    /home/ksu/boost-libs/libboost_program_options.a
1,2M    /home/ksu/boost-libs/libboost_serialization.a
824K    /home/ksu/boost-libs/libboost_graph.a
776K    /home/ksu/boost-libs/libboost_wserialization.a
400K    /home/ksu/boost-libs/libboost_filesystem.a
```
