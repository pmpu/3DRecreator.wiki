## DLL export/import

[Статья на wikibooks](https://ru.wikibooks.org/wiki/DLL)
<br />
[Туториал на MSDN](https://msdn.microsoft.com/ru-ru/library/0603949d.aspx)
<br /> <br />
**Экспорт из кода на С/С++:**
<br />
[Код экспортируемой функции](https://github.com/pmpu/3DRecreator/blob/master/wiki_src/Simple.cpp)
<br />
Собираем проект в конфигурации dll. В папке debug находим получившийся dll-файл.
<br /> <br />
**Импорт в код на CSharp**
<br />
[Код импортированной функции](https://github.com/pmpu/3DRecreator/blob/master/wiki_src/Program.cs)
<br />
В обозревателе решений проекта на шарпе щёлкаем правой кнопкой мыши по имени проекта, находим _Добавить - Существующий элемент._
<br />
Добавляем её как ссылку (это позволит вам не копировать dll после каждой пересборки): 
<br />
![Add link](https://github.com/pmpu/3DRecreator/blob/master/wiki_src/AddLink.png?raw=true)
<br />
Правой кнопкой щёлкаем по привязанной ссылке, появившейся в обозревателе решений, заходим в свойства и выбираем "копировать, если новее":
<br />
![Copy](https://github.com/pmpu/3DRecreator/blob/master/wiki_src/DLLProperties.png?raw=true)
<br />
Запускаем код - и получаем работающую импортированную функцию!
<br />
![Result](https://github.com/pmpu/3DRecreator/blob/master/wiki_src/CSresult.png?raw=true)