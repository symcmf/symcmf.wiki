Настройки для данного бандла находятся в файле 

    sonata_media.yml. (app/config/sonata).

данный файл отвечает за настройку медиа провайдеров, формат просмотра изображений, путь и расположение папки для загрузки изображений.

_**default_context**_ - параметр, отвечающий за то, какой по-умолчанию будет выбран контекст 

_**db_driver**_ - параметр, отвечающий за то, какой драйвер будет выбран для соединения с бд

_**contexts **_- параметр, отвечающий за возможность добавления различных media файло различному контексту.

    contexts:
       default:  наименования контекста
           providers: провайдеры, которые будут использованы при работе данного контекста
              - sonata.media.provider.dailymotion
              - sonata.media.provider.youtube
              - sonata.media.provider.image
              - sonata.media.provider.file
              - sonata.media.provider.vimeo

           formats: форматы, которые будут доступны для данного контекста
              small: { width: 100 , quality: 70}
              big:   { width: 500 , quality: 70}

     cdn:
       server:
         path: /uploads/media #http://media.sonata-project.org/

_**filesystem**_- параметр, отвечающий за загрузку файлов, использую файловую систему сервера

     filesystem:
        local:
          directory:  "%kernel.root_dir%/../web/uploads/media"
          create:     false

     providers:
        image:
           resizer: sonata.media.resizer.square

Полную информацию о настройке можно найти по ссылке [Advanced configuration (Media Bundle)](https://sonata-project.org/bundles/media/3-x/doc/reference/advanced_configuration.html)
