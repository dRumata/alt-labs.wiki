
Основное использование

В этом руководстве вы будете использовать `grep`для поиска различных слов и фраз в Стандартной общественной лицензии GNU версии 3 .
Если вы используете систему Ubuntu, вы можете найти файл в `/usr/share/common-licenses`папке. Скопируйте его в свой домашний каталог:


    $ cp /usr/share/common-licenses/GPL-3 . 

 
Если вы используете другую систему, используйте `curl`команду для загрузки копии:

    $ curl -o GPL-3 https://www.gnu.org/licenses/gpl-3.0.txt

 
В этом руководстве вы также будете использовать файл лицензии BSD. В Linux вы можете скопировать это в свой домашний каталог с помощью следующей команды:

    $ cp /usr/share/common-licenses/BSD . 
    либо скачать с https://opensource.org/licenses/BSD-3-Clause

 
Если вы используете другую систему, создайте файл с помощью следующей команды:

    $ cat << 'EOF' > BSD 
    $ Copyright (c) The Regents of the University of California. 
    $ All rights reserved. 
    $  
    $ Redistribution and use in source and binary forms, with or without 
    $ modification, are permitted provided that the following conditions 
    $ are met: 
    $ 1. Redistributions of source code must retain the above copyright 
    $  notice, this list of conditions and the following disclaimer. 
    $ 2. Redistributions in binary form must reproduce the above copyright 
    $  notice, this list of conditions and the following disclaimer in the 
    $  documentation and/or other materials provided with the distribution. 
    $ 3. Neither the name of the University nor the names of its contributors 
    $  may be used to endorse or promote products derived from this software 
    $  without specific prior written permission. 
    $  
    $ THIS SOFTWARE IS PROVIDED BY THE REGENTS AND CONTRIBUTORS ``AS IS'' AND 
    $ ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE 
    $ IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE 
    $ ARE DISCLAIMED. IN NO EVENT SHALL THE REGENTS OR CONTRIBUTORS BE LIABLE 
    $ FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL 
    $ DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS 
    $ OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) 
    $ HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT 
    $ LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY 
    $ OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF 
    $ SUCH DAMAGE. 
    $ EOF 

 

Теперь, когда у вас есть файлы, вы можете приступить к работе с `grep`.
В самой простой форме вы используете `grep`для сопоставления буквальных шаблонов в текстовом файле. Это означает, что если вы передадите `grep`слово для поиска, он распечатает каждую строку в файле, содержащую это слово.
Выполните следующую команду для `grep`поиска каждой строки, содержащей слово `GNU`:

    $ grep "GNU" GPL-3 

 

Первый аргумент `GNU`- это шаблон, который вы ищете, а второй аргумент `GPL-3`- это входной файл, который вы хотите найти.
В результате каждая строка будет содержать текст шаблона:

    
           
    
            Output
           
                        GNU GENERAL PUBLIC LICENSE
      The GNU General Public License is a free, copyleft license for
    the GNU General Public License is intended to guarantee your freedom to
    GNU General Public License for most of our software; it applies also to
      Developers that use the GNU GPL protect your rights with two steps:
      "This License" refers to version 3 of the GNU General Public License.
      13. Use with the GNU Affero General Public License.
    under version 3 of the GNU Affero General Public License into a single
    ...
    ...

В некоторых системах искомый шаблон будет выделен на выходе.

Общие параметры
По умолчанию `grep`будет искать точно указанный шаблон во входном файле и возвращать найденные строки. Вы можете сделать это поведение более полезным, добавив несколько дополнительных флагов в `grep`.
Если вы хотите `grep`игнорировать «регистр» в параметре поиска и искать варианты как в верхнем, так и в нижнем регистре, вы можете указать параметр `-i`или `--ignore-case`.
Найдите каждое вхождение слова `license`(в верхнем, нижнем или смешанном регистре) в том же файле, что и раньше, с помощью следующей команды:

    $ grep -i "license" GPL-3 

 
Полученные результаты содержат: `LICENSE`, `license`, и `License`:

    
           
    
            Output
           
                        GNU GENERAL PUBLIC LICENSE
     of this license document, but changing it is not allowed.
      The GNU General Public License is a free, copyleft license for
      The licenses for most software and other practical works are designed
    the GNU General Public License is intended to guarantee your freedom to
    GNU General Public License for most of our software; it applies also to
    price.  Our General Public Licenses are designed to make sure that you
    (1) assert copyright on the software, and (2) offer you this License
      "This License" refers to version 3 of the GNU General Public License.
      "The Program" refers to any copyrightable work licensed under this
    ...
    ...

Если бы был экземпляр с `LiCeNsE`, он также был бы возвращен.
Если вы хотите найти все строки, которые не содержат указанный шаблон, вы можете использовать параметр `-v`или `--invert-match`.
Найдите каждую строку, которая не содержит слова `the`в лицензии BSD, с помощью следующей команды:


    $ grep -v "the" BSD 

 
Вы получите такой вывод:

    
           
    
            Output
           
    All rights reserved.
    
    Redistribution and use in source and binary forms, with or without
    are met:
        may be used to endorse or promote products derived from this software
        without specific prior written permission.
    
    THIS SOFTWARE IS PROVIDED BY THE REGENTS AND CONTRIBUTORS ``AS IS'' AND
    ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
    ...
    ...

Поскольку вы не указали параметр «игнорировать регистр», последние два элемента были возвращены как не содержащие слова `the`.
Часто бывает полезно знать номер строки, в которой происходит совпадение. Вы можете сделать это с помощью параметра `-n`или `--line-number`. Повторите предыдущий пример с добавленным флагом:

    $ grep -vn "the" BSD 

 
Это вернет следующий текст:

    
           
    
            Output
           
    2:All rights reserved.
    3:
    4:Redistribution and use in source and binary forms, with or without
    6:are met:
    13:   may be used to endorse or promote products derived from this software
    14:   without specific prior written permission.
    15:
    16:THIS SOFTWARE IS PROVIDED BY THE REGENTS AND CONTRIBUTORS ``AS IS'' AND
    17:ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
    ...
    ...

Теперь вы можете ссылаться на номер строки, если хотите внести изменения в каждую строку, которая не содержит `the`. Это особенно удобно при работе с исходным кодом.

Регулярные выражения

Во введении вы узнали, что это `grep`означает «печать глобального регулярного выражения». «Регулярное выражение» - это текстовая строка, описывающая конкретный шаблон поиска.
В разных приложениях и языках программирования регулярные выражения реализуются немного по-разному. В этом уроке вы изучите лишь небольшую часть способа, `grep`описывающего его шаблоны.

Буквальные совпадения
В предыдущих примерах этого руководства, когда вы искали слова `GNU`и `the`, вы фактически искали базовые регулярные выражения, которые соответствовали точной строке символов `GNU`и `the`. Шаблоны, которые точно определяют символы, которые должны быть сопоставлены, называются «литералами», потому что они соответствуют шаблону буквально, символ за символом.
Полезно думать об этом как о сопоставлении строки символов, а не о сопоставлении слова. Это различие станет более важным по мере того, как вы изучите более сложные шаблоны.
Все буквенные и числовые символы (а также некоторые другие символы) сопоставляются буквально, если они не изменены другими механизмами выражения.

Якорные матчи
Якоря - это специальные символы, которые указывают, где в строке должно произойти совпадение, чтобы оно было допустимым.
Например, используя якоря, вы можете указать, что хотите знать только те строки, которые совпадают `GNU`в самом начале строки. Для этого вы можете использовать `^`якорь перед литеральной строкой.
Выполните следующую команду, чтобы выполнить поиск в `GPL-3`файле и найти строки, которые `GNU`встречаются в самом начале строки:

    $ grep "^GNU" GPL-3 

 
Эта команда вернет следующие две строки:

    
           
    
            Output
           
    GNU General Public License for most of our software; it applies also to
    GNU General Public License, you may choose any version ever published

Точно так же вы используете `$`привязку в конце шаблона, чтобы указать, что совпадение будет действительным только в том случае, если оно встречается в самом конце строки.
Эта команда будет соответствовать каждой строке, заканчивающейся словом `and`в `GPL-3`файле:

    $ grep "and$" GPL-3 

 
Вы получите такой вывод:

    
           
    
            Output
           
    that there is no warranty for this free software.  For both users' and
      The precise terms and conditions for copying, distribution and
      License.  Each licensee is addressed as "you".  "Licensees" and
    receive it, in any medium, provided that you conspicuously and
        alternative is allowed only occasionally and noncommercially, and
    network may be denied when the modification itself materially and
    adversely affects the operation of the network or violates the rules and
    provisionally, unless and until the copyright holder explicitly and
    receives a license from the original licensors, to run, modify and
    make, use, sell, offer for sale, import and otherwise run, modify and

Соответствие любому персонажу
Знак точки (.) Используется в регулярных выражениях для обозначения того, что в указанном месте может существовать любой отдельный символ.
Например, чтобы сопоставить что-либо в `GPL-3`файле, содержащее два символа, а затем строку `cept`, вы должны использовать следующий шаблон:

    $ grep "..cept" GPL-3 

 
Эта команда возвращает следующий вывод:

    
           
    
            Output
           
    use, which is precisely where it is most unacceptable.  Therefore, we
    infringement under applicable copyright law, except executing it on a
    tells the user that there is no warranty for the work (except to the
    License by making exceptions from one or more of its conditions.
    form of a separately written license, or stated as exceptions;
      You may not propagate or modify a covered work except as expressly
      9. Acceptance Not Required for Having Copies.
    ...
    ...

Этот выход имеет экземпляры обоих `accept`и `except`и вариации этих двух слов. Образец также подошел `z2cept`бы, если бы он тоже был найден.

Выражения в скобках
Поместив группу символов в квадратные скобки ( `\[`и `\]`), вы можете указать, что символ в этой позиции может быть любым одним символом из группы скобок.
Например, чтобы найти строки, содержащие `too`или `two`, вы должны кратко указать эти варианты, используя следующий шаблон:

    $ grep "t[wo]o" GPL-3 

 
Выходные данные показывают, что в файле существуют оба варианта:

    
           
    
            Output
           
    your programs, too.
    freedoms that you received.  You must make sure that they, too, receive
      Developers that use the GNU GPL protect your rights with two steps:
    a computer network, with no transfer of a copy, is not conveying.
    System Libraries, or general-purpose tools or generally available free
        Corresponding Source from a network server at no charge.
    ...
    ...

Обозначение скобок дает вам несколько интересных возможностей. Вы можете сопоставить шаблон с чем угодно, кроме символов в скобках, начав список символов в скобках с `^`символа.
Этот пример похож на шаблон `.ode`, но не будет соответствовать шаблону `code`:

    $ grep "[^c]ode" GPL-3 

 
Вот результат, который вы получите:

    
           
    
            Output
           
      1. Source Code.
        model, to give anyone who possesses the object code either (1) a
    the only significant mode of use of the product.
    notice like this when it starts in an interactive mode:

Обратите внимание, что во второй возвращаемой строке на самом деле есть слово `code`. Это не ошибка регулярного выражения или grep. Скорее, эта строка была возвращена, потому что ранее в строке был найден образец `mode`, найденный в слове `model`. Строка была возвращена, потому что был экземпляр, соответствующий шаблону.
Еще одна полезная особенность скобок заключается в том, что вы можете указать диапазон символов вместо того, чтобы вводить каждый доступный символ по отдельности.
Это означает, что если вы хотите найти каждую строку, начинающуюся с заглавной буквы, вы можете использовать следующий шаблон:

    $ grep "^[A-Z]" GPL-3 

 
Вот результат, который возвращает это выражение:

    
           
    
            Output
           
    GNU General Public License for most of our software; it applies also to
    States should not allow patents to restrict development and use of
    License.  Each licensee is addressed as "you".  "Licensees" and
    Component, and (b) serves only to enable use of the work with that
    Major Component, or to implement a Standard Interface for which an
    System Libraries, or general-purpose tools or generally available free
    Source.
    User Product is transferred to the recipient in perpetuity or for a
    ...
    ...

Из-за некоторых устаревших проблем сортировки часто более точным является использование классов символов POSIX вместо диапазонов символов, как вы только что использовали.
Обсуждение каждого символьного класса POSIX выходит за рамки этого руководства, но пример, который будет выполнять ту же процедуру, что и предыдущий, использует `\[:upper:\]`символьный класс в селекторе скобок:

    $ grep "^[[:upper:]]" GPL-3 

 
Результат будет таким же, как и раньше.

Повторять шаблон ноль или более раз
Наконец, одним из наиболее часто используемых метасимволов является звездочка или `*`, что означает «повторение предыдущего символа или выражения ноль или более раз».
Чтобы найти каждую строку в `GPL-3`файле, содержащую открывающую и закрывающую круглые скобки, только с буквами и одиночными пробелами между ними, используйте следующее выражение:

    $ grep "([A-Za-z ]*)" GPL-3 

 
Вы получите следующий результат:

    
           
    
            Output
           
     Copyright (C) 2007 Free Software Foundation, Inc.
    distribution (with or without modification), making available to the
    than the work as a whole, that (a) is included in the normal form of
    Component, and (b) serves only to enable use of the work with that
    (if any) on which the executable work runs, or a compiler used to
        (including a physical distribution medium), accompanied by the
        (including a physical distribution medium), accompanied by a
        place (gratis or for a charge), and offer equivalent access to the
    ...
    ...

До сих пор вы использовали точки, звездочки и другие символы в своих выражениях, но иногда вам нужно искать именно эти символы.

Экранирование мета-символов
Бывают случаи, когда вам нужно искать буквальную точку или буквальную открывающую скобку, особенно при работе с исходным кодом или файлами конфигурации. Поскольку эти символы имеют особое значение в регулярных выражениях, вам нужно «экранировать» эти символы, чтобы указать, `grep`что вы не хотите использовать их особое значение в этом случае.
Вы экранируете символы, используя символ обратной косой черты ( `\`) перед символом, который обычно имеет особое значение.
Например, чтобы найти любую строку, которая начинается с заглавной буквы и заканчивается точкой, используйте следующее выражение, которое экранирует конечную точку, чтобы оно представляло буквальную точку вместо обычного значения «любого символа»:

    $ grep "^[A-Z].*\.$" GPL-3 

 
Вот результат, который вы увидите:

    
           
    
            Output
           
    Source.
    License by making exceptions from one or more of its conditions.
    License would be to refrain entirely from conveying the Program.
    ALL NECESSARY SERVICING, REPAIR OR CORRECTION.
    SUCH DAMAGES.
    Also add information on how to contact you by electronic and paper mail.

Теперь давайте посмотрим на другие варианты регулярных выражений.

Расширенные регулярные выражения

Команда `grep`поддерживает более обширный язык регулярных выражений, используя `-E`флаг или вызывая `egrep`команду вместо `grep`.
Эти параметры открывают возможности «расширенных регулярных выражений». Расширенные регулярные выражения включают в себя все основные метасимволы, а также дополнительные метасимволы для выражения более сложных совпадений.
Группировка
Одна из наиболее полезных возможностей, которые открывают расширенные регулярные выражения, - это возможность группировать выражения вместе, чтобы управлять ими или ссылаться на них как на одно целое.
Чтобы сгруппировать выражения, заключите их в круглые скобки. Если вы хотите использовать круглые скобки без использования расширенных регулярных выражений, вы можете экранировать их с помощью обратной косой черты, чтобы включить эту функцию. Это означает, что следующие три выражения функционально эквивалентны:

    $ grep "\(grouping\)" file.txt 
    $ grep -E "(grouping)" file.txt 
    $ egrep "(grouping)" file.txt 

 
Чередование
Подобно тому, как выражения в квадратных скобках могут указывать различные возможные варианты для совпадений одного символа, чередование позволяет вам указывать альтернативные совпадения для строк или наборов выражений.
Чтобы указать чередование, используйте вертикальную черту `|`. Они часто используются в группировке в скобках, чтобы указать, что одна из двух или более возможностей должна считаться совпадающей.
В тексте можно найти либо `GPL`или `General Public License`:

    $ grep -E "(GPL|General Public License)" GPL-3 

 
Результат выглядит так:

    
           
    
            Output
           
      The GNU General Public License is a free, copyleft license for
    the GNU General Public License is intended to guarantee your freedom to
    GNU General Public License for most of our software; it applies also to
    price.  Our General Public Licenses are designed to make sure that you
      Developers that use the GNU GPL protect your rights with two steps:
      For the developers' and authors' protection, the GPL clearly explains
    authors' sake, the GPL requires that modified versions be marked as
    have designed this version of the GPL to prohibit the practice for those
    ...
    ...

Чередование может выбирать между более чем двумя вариантами путем добавления дополнительных вариантов в группу выбора, разделенных дополнительными `|`символами вертикальной черты ( ).

Квантификаторы
Подобно `*`метасимволу, который соответствует предыдущему символу или набору символов ноль или более раз, существуют другие метасимволы, доступные в расширенных регулярных выражениях, которые определяют количество вхождений.
Чтобы сопоставить символ ноль или один раз, вы можете использовать этот `?`символ. Это делает символы или наборы символов, которые были раньше, по сути необязательными.
Следующие совпадения `copyright`и `right`добавление `copy`в необязательную группу:

    grep -E "(copy)?right" GPL-3 

 
Вы получите такой вывод:

    
           
    
            Output
           
     Copyright (C) 2007 Free Software Foundation, Inc.
      To protect your rights, we need to prevent others from denying you
    these rights or asking you to surrender the rights.  Therefore, you have
    know their rights.
      Developers that use the GNU GPL protect your rights with two steps:
    (1) assert copyright on the software, and (2) offer you this License
      "Copyright" also means copyright-like laws that apply to other kinds of
    ...

Символ `+`соответствует выражению один или несколько раз. Это почти похоже на `*`метасимвол, но с `+`символом выражение должно совпадать хотя бы один раз.
Следующее выражение соответствует строке `free`плюс один или несколько символов, не являющихся пробелами:

    $ grep -E "free[^[:space:]]+" GPL-3 

 
Вы увидите этот вывод:

    
           
    
            Output
           
      The GNU General Public License is a free, copyleft license for
    to take away your freedom to share and change the works.  By contrast,
    the GNU General Public License is intended to guarantee your freedom to
      When we speak of free software, we are referring to freedom, not
    have the freedom to distribute copies of free software (and charge for
    you modify it: responsibilities to respect the freedom of others.
    freedomss that you received.  You must make sure that they, too, receive
    protecting users' freedom to change the software.  The systematic
    of the GPL, as needed to protect the freedom of users.
    patents cannot be used to render the program non-free.

Указание повторения совпадений
Чтобы указать, сколько раз совпадение повторяется, используйте фигурные скобки ( `{`и `}`). Эти символы позволяют указать точное число, диапазон или верхнюю или нижнюю границу количества раз, которое может совпадать выражение.
Используйте следующее выражение, чтобы найти все строки в `GPL-3`файле, содержащие тройные гласные:

    $ grep -E "[AEIOUaeiou]{3}" GPL-3 

 
Каждая возвращенная строка содержит слово с тремя гласными:

    
           
    
            Output
           
    changed, so that their problems will not be attributed erroneously to
    authors of previous versions.
    receive it, in any medium, provided that you conspicuously and
    give under the previous paragraph, plus a right to possession of the
    covered work so as to satisfy simultaneously your obligations under this

Чтобы сопоставить любые слова, содержащие от 16 до 20 символов, используйте следующее выражение:

    $ grep -E "[[:alpha:]]{16,20}" GPL-3 

 
Вот результат этой команды:

    
           
    
            Output
           
        certain responsibilities if you distribute copies of the software, or if
        you modify it: responsibilities to respect the freedom of others.
            c) Prohibiting misrepresentation of the origin of that material, or

Отображаются только строки, содержащие слова такой длины.

Заключение

`grep` полезен для поиска шаблонов в файлах или в иерархии файловой системы, поэтому стоит потратить время на освоение его параметров и синтаксиса.
Регулярные выражения еще более универсальны и могут использоваться во многих популярных программах. Например, многие текстовые редакторы реализуют регулярные выражения для поиска и замены текста.
Более того, большинство современных языков программирования используют регулярные выражения для выполнения процедур с определенными фрагментами данных. Как только вы поймете регулярные выражения, вы сможете передать эти знания для решения многих общих задач, связанных с компьютером, от выполнения расширенного поиска в текстовом редакторе до проверки ввода данных пользователем.
