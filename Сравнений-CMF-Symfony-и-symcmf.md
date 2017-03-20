Чтобы показать актуальность данной разработки было проведено сравнение систем :
[CMF Symfony](http://cmf.symfony.com/) и [Symcmf](https://github.com/symcmf/symcmf/)

| Feature | [CMF Symfony](http://cmf.symfony.com/)  | Характеристики | [Symcmf](https://github.com/symcmf/symcmf/) | Характеристики  |
| -------------| ------------- | ------------- | ------------- | ------------- |
| BlocksBundle | + | Использует BlockBundle. Создание блока определенного типа происходит при помощи кода. Можно создать свой собственный тип блока при помощи кода. Поддержка кэширования. Работает на основе SonataBlockBundle. Рендеринг блока при помощи функции sonata_block_render   | +  | Использует SonataBlockBundle. Добавление блока происходит при помощи composer при редактировании страницы. Поддержка кэширования.  |
| ContentBundle| +  | Использует ContentBundle. Создает документ "StaticContent" может использоваться для статического контекста. Чаще как страница с "title" и "body" | +  | Использует PageBundle + BlockBundle. Создание страницы включает создание route, добавить контекст на страницу можно при помощи блоков  |
| MediaBundle  | +  | Использует MediaBundle. Предоставляет возможность работать с изображениями и файлами. Поддерживает адаптеры LiipImagine, elFinder, Gaufrette. Можно добавить элемент загрузки на форму редактирования | +  | Использует SonataMediaBundle. Предоставляет возможность работать с файлами, изображениями и видеофайлами. Создавать галерею изображений. Добавлять блоки "галерея", "медиафайл с тектом" и "медиафайл" |
|     Menu     | +  | Использует CmfMenuBundle с использование  KnpMenuBundle.Позволяет программно создавать меню и добавлять в бд. Рендеринг меню в шаблоне происходит при помощи команды knp_menu_render(). Видимость меню пользователям с различными роля контролируется при помощи Voter | +  | Использует KnpMenuBundle. Меню добавляется программно, после чего фиксируется в сервисах. Далее при помощи Blockа Menu данное меню можно добавить на страницу. Также меню можно добавить в шаблон при помощи команды knp_menu_render() |
| Routers      | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Seo          | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| TreeView     | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| MultiLocale  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |