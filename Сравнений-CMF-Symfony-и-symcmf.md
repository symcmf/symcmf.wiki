Чтобы показать актуальность данной разработки было проведено сравнение систем :
[CMF Symfony](http://cmf.symfony.com/) и [Symcmf](https://github.com/symcmf/symcmf/)

| Feature | [CMF Symfony](http://cmf.symfony.com/)  | Характеристики | [Symcmf](https://github.com/symcmf/symcmf/) | Характеристики  |
| -------------| ------------- | ------------- | ------------- | ------------- |
| BlocksBundle | + | Использует BlockBundle. Создание блока определенного типа происходит при помощи кода. Можно создать свой собственный тип блока при помощи кода. Поддержка кэширования. Работает на основе SonataBlockBundle. Рендеринг блока при помощи функции sonata_block_render   | +  | Использует SonataBlockBundle. Добавление блока происходит при помощи composer при редактировании страницы. Поддержка кэширования.  |
| ContentBundle| +  | Использует ContentBundle. Создает документ "StaticContent" может использоваться для статического контекста. Чаще как страница с "title" и "body". Пример создания http://symfony.com/doc/master/cmf/bundles/content/introduction.html#usage   | +  | Использует PageBundle + BlockBundle. Создание страницы включает создание route, добавить контекст на страницу можно при помощи блоков  |
| MediaBundle  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
|     Menu     | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Routers      | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| Seo          | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| TreeView     | Content Cell  | Content Cell  | Content Cell  | Content Cell  |
| MultiLocale  | Content Cell  | Content Cell  | Content Cell  | Content Cell  |