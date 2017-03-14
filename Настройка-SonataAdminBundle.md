Настройки для данного бандла находятся в файле 

     sonata_admin.yml (app/config/sonata)

Данный файл отвечает за самые основные настройки панели администратора. Пример ниже описывает сущности, которые будут отображены в меню в панели администратора.  

    dashboard #параметр, отвечающий за представление сущностей в панели администратора 
       groups:
          sonata.admin.group.content: #наименование группы сущностей (программное)
             label:           sonata_administration
             label_catalogue: SonataAdminBundle
             icon:            '<i class="fa fa-th"></i>'
             items: #коллекция всех сущностей, относящихся к данной группе 
                    - sonata.news.admin.comment 
                    - sonata.news.admin.post
                    - sonata.media.admin.media
                    - sonata.media.admin.gallery
