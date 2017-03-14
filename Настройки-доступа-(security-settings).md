Файл с настройка безопасности находится по пути 

     app/config/security.yml. 

Данный файл отвечает за доступ пользователей различным страницам, поведению системы на различные действия. Так же в этом файле описаны роли, доступный в системе пользователям. 

     security:
        # данный сектор описывает роли, доступные в приложении 
        role_hierarchy:
             ROLE_ADMIN:       ROLE_USER
             ROLE_SUPER_ADMIN: [ROLE_USER, ROLE_SONATA_ADMIN, ROLE_ADMIN, ROLE_ALLOWED_TO_SWITCH, SONATA]
             SONATA:
                 - ROLE_SONATA_PAGE_ADMIN_PAGE_EDIT  # закомментрировать это при использовании ACL
                 - ROLE_SONATA_PAGE_ADMIN_BLOCK_EDIT
        providers:
             in_memory:
                 memory: ~
             # данный параметр описывает по какому правилу будет заходить юзер в систему (username/email) 
             fos_userbundle:
                 id: fos_user.user_manager

        encoders:
             FOS\UserBundle\Model\UserInterface: sha512

        firewalls:
             # группа ‘admin’ описывает поведение системы при логировании юзера
             admin:
                 pattern:  ^/admin/
                 context:  user
                 form_login:
                      provider:       fos_userbundle
                      login_path:     /admin/login
                      use_forward:    false
                      check_path:     /admin/login_check
                      failure_path:   null
                 logout:
                      path:           /admin/logout
                      anonymous:  true 

            # disables authentication for assets and the profiler, adapt it according to your needs
            dev:
                 pattern: ^/(_(profiler|wdt)|css|images|js)/
                 security: false

            main:
                 pattern: ^/
                 context:            user
                 form_login:
                      provider:       fos_userbundle
                      csrf_provider:  form.csrf_provider
                      login_path:     /login
                      check_path:     /login_check
                      # данный параметр отвечает за возможность логироваться в системе при помощи социальных сетей
                 oauth:
                      resource_owners:
                           facebook:    "/login/check-facebook"
                           google:      "/login/check-google"
                      login_path:     /login
                      failure_path:   /login
                      oauth_user_provider:
                           service: fos_user_provider
                 logout:
                      handlers: ['sonata.page.cms_manager_selector']
                 anonymous:  true

           login:
                 pattern:  ^/login$
                 security: false
                 remember_me:
                      key: "%secret%"
                      lifetime: 31536000 # 365 days in seconds
                      path: /
                      domain: ~ # Defaults to the current domain from $_SERVER

        # описание правил доступа на определенные страницы 
        access_control:
           # Ccылки FOSUserBundle должны быть доступны анонимным пользователям
           - { path: ^/login$, role: IS_AUTHENTICATED_ANONYMOUSLY }
           - { path: ^/register, role: IS_AUTHENTICATED_ANONYMOUSLY }
           - { path: ^/resetting, role: IS_AUTHENTICATED_ANONYMOUSLY }
           - { path: ^/profile/, role: IS_AUTHENTICATED_FULLY }

           # Страница входа администратора должна быть доступна без учетных данных.
           - { path: ^/admin/login$, role: IS_AUTHENTICATED_ANONYMOUSLY }
           - { path: ^/admin/logout$, role: IS_AUTHENTICATED_ANONYMOUSLY }
           - { path: ^/admin/login_check$, role: IS_AUTHENTICATED_ANONYMOUSLY }

           # Secured part of the site
           # This config requires being logged for the whole site
           # and having the admin role for the admin part.
           # Change these rules to adapt them to your needs
           - { path: ^/admin/, role: [ROLE_ADMIN, ROLE_SONATA_ADMIN] }
           - { path: ^/.*, role: IS_AUTHENTICATED_ANONYMOUSLY }







