Настройки для данного бандла находятся в файлике 

     sonata_seo.yml (app/config/sonata). 

Данный файл позволяет описать seo информацию для главной страницы сайта. Описать правила, по которым будут взяты страницы в файл sitemap. 

     encoding:         UTF-8
        # описание seo информации для главной страницы сайта 
        page:
            title:            "%title%" 
            default:          sonata.seo.page.default
            # описание meta-данных для главной страницы 
            metas: 
              name:
                 keywords:     foo bar
                 description:  The description
                 robots:       index, follow

              property:
                 # Facebook application settings
                 #'fb:app_id':          XXXXXX
                 #'fb:admins':          admin1, admin2

                 # Open Graph information
                 # see http://developers.facebook.com/docs/opengraphprotocol/#types or http://ogp.me/
                 'og:site_name':       Symfony CMF
                 'og:description':     Demo of Symfony CMF

              http-equiv:
                 'Content-Type':         text/html; charset=utf-8
                 #'X-Ua-Compatible':      IE=EmulateIE7

              charset:
                 UTF-8:    ''
        head:
             'xmlns':              http://www.w3.org/1999/xhtml
             'xmlns:og':           http://opengraphprotocol.org/schema/
             #'xmlns:fb':           "http://www.facebook.com/2008/fbml"

### Описание правил и настроек для формирования файла sitemap

    sitemap:
        services:
            - app.sitemap_service
        # в данном секторе описаны правила получения выборок из бд для формирования страниц 
        doctrine_orm:
            # media
            - { types: [image], connection: doctrine.dbal.default_connection, route: sonata_media_view, parameters: {id: null},                                        query: "SELECT id, updated_at as lastmod, 'weekly' as changefreq, '0.5' as priority FROM media__media WHERE enabled = true" }

            # blog post
            - { group: "news",  connection: doctrine.dbal.default_connection, route: sonata_news_view, parameters: {permalink: null}, query: "SELECT CONCAT_WS('/', YEAR(created_at), MONTH(created_at), DAY(created_at), slug) as permalink , updated_at as lastmod, 'weekly' as changefreq, '0.5' as priority FROM news__post WHERE enabled = 1 AND (publication_date_start IS NULL OR publication_date_start <= NOW())" }

            # page - works only for one site, please adapt the code if required
            - { connection: doctrine.dbal.default_connection, route: page_slug, parameters: {path: null}, query: "SELECT url as path, updated_at as lastmod, 'weekly' as changefreq, '0.5' as priority FROM page__snapshot WHERE route_name = 'page_slug' AND enabled = 1 AND (publication_date_start IS NULL OR publication_date_start <= NOW())" }

            # product categories
            - { connection: doctrine.dbal.default_connection, route: sonata_catalog_category, parameters: {category_id: null, category_slug: null}, query: "SELECT id as category_id, slug as category_slug, updated_at as lastmod, 'weekly' as changefreq, '0.5' as priority FROM classification__category WHERE enabled = true" }

Более подробная информация о формировании sitemap описана в по ссылке [sitemap configuration](https://sonata-project.org/bundles/seo/2-x/doc/reference/sitemap.html)

