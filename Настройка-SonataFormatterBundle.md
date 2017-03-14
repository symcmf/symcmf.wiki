Настройки для данного бандла находятся в файлике 

     sonata_formatter.yml (app/config/sonata). 

Данный файл позволяет описать форматы, которые будут использованы при вводе информации на странице. так же настроить шаблон редактора, задать основные настройки редактора ckeditor.

     ckeditor:   # настройка для описания оформления редактора ckeditor
        templates:
            browser:  'SonataFormatterBundle:Ckeditor:browser.html.twig'
            upload:   'SonataFormatterBundle:Ckeditor:upload.html.twig'

     formatters: # секция всех доступных форматов для ввода текстовой информации
        markdown:
            service: sonata.formatter.text.markdown
                 extensions:
                     - sonata.formatter.twig.control_flow
                     - sonata.formatter.twig.gist
                   # cохраните это комментарий, если вы не используете пакет мультимедиа
                   # - sonata.media.formatter.twig 
        text:
            service: sonata.formatter.text.text
                 extensions:
                     - sonata.formatter.twig.control_flow
                     - sonata.formatter.twig.gist
                   # - sonata.media.formatter.twig
        rawhtml:
            service: sonata.formatter.text.raw
                 extensions:
                     - sonata.formatter.twig.control_flow
                     - sonata.formatter.twig.gist
                   # - sonata.media.formatter.twig
        richhtml:
            service: sonata.formatter.text.raw
                 extensions:
                     - sonata.formatter.twig.control_flow
                     - sonata.formatter.twig.gist
                   # - sonata.media.formatter.twig
        twig:
            service: sonata.formatter.text.twigengine
                extensions: [] # Twig formatter cannot have extensions

### Настройка вида ckeditor 
    ivory_ck_editor:
        default_config: default
          configs:
            default:
               toolbar: full
            news:
            # Панель инструментов по умолчанию
               toolbar:
                  - [Bold, Italic, Underline, -, Cut, Copy, Paste, PasteText, PasteFromWord, -, Undo, Redo, -, NumberedList, BulletedList, -, Outdent, Indent, -, Blockquote, -, Image, Link, Unlink, Table]
                  - [Format, Maximize, Source]

               filebrowserBrowseRoute: admin_sonata_media_media_ckeditor_browser
               filebrowserImageBrowseRoute: admin_sonata_media_media_ckeditor_browser
               
               # Показывать изображения по умолчанию при нажатии кнопки просмотра изображений
               filebrowserImageBrowseRouteParameters:
                  provider: sonata.media.provider.image
               filebrowserUploadRoute: admin_sonata_media_media_ckeditor_upload
               filebrowserUploadRouteParameters:
                  provider: sonata.media.provider.file
               
               # Загружать файл как изображение при отправке файла из диалогового окна изображений
               filebrowserImageUploadRoute: admin_sonata_media_media_ckeditor_upload
               filebrowserImageUploadRouteParameters:
                  provider: sonata.media.provider.image
                  context: my-context # Необязательно, для загрузки в пользовательском контексте

Подробнее о ckeditor и тонкостях настройки по ссылке [ckeditor](https://sonata-project.org/bundles/formatter/master/doc/reference/ckeditor_medias.html)

