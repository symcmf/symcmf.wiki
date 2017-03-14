Настройки для данного бандла находятся в файле 

     sonata_block.yml ( app/config/sonata ). 

Данный файл содержит список тех блоков, которые можно будет добавить в контекст на странице, создаваемые при помощи _**PageBundle**_, содержит список всех созданных меню, доступных на добавление в качестве блока на страницу.

**blocks** - переменная, которая содержит коллекцию всех доступных блоков на добавление. 

_Пример_:
     
     blocks:
        sonata.block.service.text:
        sonata.block.service.container:
        sonata.block.service.rss:

**menus** - переменная, которая содержит коллекцию всех доступных меню на добавление. 

**_Как добавить меню описано в пункте_**: [Как добавить меню](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BC%D0%B5%D0%BD%D1%8E)

_Пример:_ 

     menus:
       "AppBundle:MenuBuilder:createMainMenu": "Main Menu"



 
