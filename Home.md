

# Структура Symfony CMF

Для начала работы с **Symfony CMF** нужно перейти в панель администратора. Для этого вам необходимы доступы пользователя с ролью _**SUPER_ADMIN**_. При установке проект по умолчанию создается профиль с такой ролью. 

_username_: root

_email_: root@domain.com

_password_: root

_**Настоятельно рекомендуем сменить пароль после первого использования!**_

Переходим на страницу admin/login. Вводим данные (логин и пароль), после происходит редирект на страницу admin/dashboard.

Панель содержит 5 секций по управлению CMF. 

## Раздел "Content"
Содержит сущности по добавлению и управлению контекстом на страницах. 
* Сущность **Comments** отвечает за комментарии к какому-то посту пользователя. 
* Сущность **Post** позволяет создавать записи от имени пользователя с возможность добавления комментариев.
* Сущность **Media** позволяет добавлять медиа файлы на хост и использовать их в дальнейшем при использовании CMF. 
* Сущность **Gallery** группирует в так называемую “галерею” медиа файлы. 

## Раздел "Classification"
Содержит сущности, предоставляющие возможность группировать, классифицировать созданные контекстные данные.  

* Сущность **Categories** позволяет создавать категории, которые в дальнейшем могут быть использованы для группировки постов или загруженных файлов на сайте.
* Сущность **Tags** позволяет создавать так называемые ключи (обозначения), при помощи которых также можно группировать/классифицировать созданные контекстные сущности. 
* Сущность **Collection** позволяет группировать в коллекцию записи пользователей.

## Раздел "Site build" 
Содержит сущности, отвечающие за построение сайта.  

* Сущность **Pages** позволяет создавать страницы на сайте, добавлять блоки на эти страницы.
* Сущность **Site** позволяет создать сущность “сайт”, которому будут принадлежать созданные страницы. 
* Сущность **Shared Block** позволяет создавать так называемые “расшариваемые блоки” - которые можно повторно использовать на различных страницах, используя уже созданные шаблон 

## Раздел "Administration" 
Содержит сущности пользователей. Данные раздел позволяется заниматься администрированием пользователей. 
* Сущность **Users** содержит список всех пользователей, зарегистрированных на сайте. Позволяет добавлять и управлять уже существующими пользователями. 
* Сущность **Groups** позволяет группировать пользователей в отдельные группы.  


## Раздел "Messages" 
Содержит сущности по работе с почтовым сервисом. Данные раздел позволяет отправлять сообщения по шаблону выбранным пользователям. 

* Сущность **Message Template** позволяет создать шаблон сообщения, которое будет отправлено пользователям. 
* Сущность **Sending messages** содержит список всех отправленных сообщения пользователям. Позволяет выбрать юзеров и шаблон сообщения для отправки. 


# Использование

Для начала необходимо ознакомиться с основными терминами, которые встречаются в документации в Symfony CMF. 
Сделать можно это по следующей ссылке: [Глоссарий Symfony CMF](https://github.com/symcmf/symcmf/wiki/%D0%93%D0%BB%D0%BE%D1%81%D1%81%D0%B0%D1%80%D0%B8%D0%B9)

## Документация

[Как добавить сайт](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D1%81%D0%B0%D0%B9%D1%82)

[Как добавить меню](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BC%D0%B5%D0%BD%D1%8E)

[Как добавить язык](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D1%8F%D0%B7%D1%8B%D0%BA)

[Как добавить галерею изображения](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B3%D0%B0%D0%BB%D0%B5%D1%80%D0%B5%D1%8E-%D0%B8%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%B6%D0%B5%D0%BD%D0%B8%D0%B9)

[Как добавить media файл](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-media-%D1%84%D0%B0%D0%B9%D0%BB)

[Как добавить категорию](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BD%D0%BE%D0%B2%D1%83%D1%8E-%D0%BA%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D1%8E)

[Как добавить новый тэг](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BD%D0%BE%D0%B2%D1%8B%D0%B9-%D1%82%D1%8D%D0%B3-(tag))

[Как создать новую запись](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D1%82%D1%8C-%D0%BD%D0%BE%D0%B2%D1%83%D1%8E-%D0%B7%D0%B0%D0%BF%D0%B8%D1%81%D1%8C-(post))

[Как добавить страницу](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BD%D0%BE%D0%B2%D1%83%D1%8E-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D1%83)

[Как добавить новый блок](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%BD%D0%BE%D0%B2%D1%8B%D0%B9-%D0%B1%D0%BB%D0%BE%D0%BA)
* [Как добавить блок "Menu"](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B1%D0%BB%D0%BE%D0%BA-%22Menu%22)
* [Как добавить блок "Media gallery"](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B1%D0%BB%D0%BE%D0%BA-%22Media-gallery%22)
* [Как добавить блок "RSS feed"](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B1%D0%BB%D0%BE%D0%BA-%22RSS-feed%22)
* [Как добавить блок "Template"](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B1%D0%BB%D0%BE%D0%BA-%22Template%22)
* [Как добавить блок "Media"](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B1%D0%BB%D0%BE%D0%BA-%E2%80%9CMedia%E2%80%9D)
* [Как добавить блок "Rich text"](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B1%D0%BB%D0%BE%D0%BA-%E2%80%9CRich-text%E2%80%9D)
* [Как добавить блок "Simple text"](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B1%D0%BB%D0%BE%D0%BA-%E2%80%9CSimple-text%E2%80%9D)
* [Как добавить блок "Feature media"](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B1%D0%BB%D0%BE%D0%BA-%22Feature-media%22)

[Как добавить шаблон сообщения](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D1%8F)

[Как отправить сообщение](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%BE%D1%82%D0%BF%D1%80%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D1%81%D0%BE%D0%BE%D0%B1%D1%89%D0%B5%D0%BD%D0%B8%D0%B5)

[Как добавить юзера](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D1%8E%D0%B7%D0%B5%D1%80%D0%B0)

[Как добавить группу юзеров](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%B8%D1%82%D1%8C-%D0%B3%D1%80%D1%83%D0%BF%D0%BF%D1%83)

Настройка Symfony CMF
* [Как изменить шаблон](https://github.com/symcmf/symcmf/wiki/%D0%9A%D0%B0%D0%BA-%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B8%D1%82%D1%8C-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD)
* [Настройки SonataAdminBundle](https://github.com/symcmf/symcmf/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-SonataAdminBundle)
* [Настройки SonataBlockBundle](https://github.com/symcmf/symcmf/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-SonataBlockBundle)
* [Настройка SonataFormatterBundle](https://github.com/symcmf/symcmf/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-SonataFormatterBundle)
* [Настройка SonataPageBundle](https://github.com/symcmf/symcmf/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-SonataPageBundle)
* [Настройка SonataSeoBundle](https://github.com/symcmf/symcmf/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-SonataSeoBundle)
* [Настройка SonataUserBundle](https://github.com/symcmf/symcmf/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-SonataUserBundle)
* [Настройка SonataMediaBundle](https://github.com/symcmf/symcmf/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-SonataMediaBundle)
* [Настройки доступа (security settings)](https://github.com/symcmf/symcmf/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0-(security-settings))


