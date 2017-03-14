Настройки для данного бандла находятся в файлике 

     sonata_user.yml (app/config/sonata). 
 
Данный файл позволяет настроить форму регистрации, профиля, подтверждения пароля. Так же модель сущности юзеров, которая будет отображена в разделе **User** в панели администратора. 

     #security_acl: true    # раскомментируйте поддержку ACL (если есть необходимость)
     manager_type: orm      # устанавливаем тип соединения с бд
     admin:                 # секция настройки панели администратора
          user:	
            class:          # класс-сущность, которая используется для определения юзера
            translation:    # бандл (или языковой провайдер)
     profile: секция профиль 
          register:
               # Таким образом можно изменять форму регистрации пользователя 
               form:
                   type:    sonata_user_registration
                   handler: sonata.user.registration.form.handler.default
                   name:    sonata_user_registration_form
                   validation_groups:
                       # Defaults:
                       - Registration
                       - Default
               # Это позволяет указать, куда вы хотите перенаправить пользователя после активации его учетной записи
               confirm:
                   redirect:
                       # Установите значение false, чтобы отключить перенаправление
                       route: 'sonata_user_profile_show'
                       route_parameters: ~

           # Профиль юзера (определяем форму)
           form:
               type:               sonata_user_profile
               handler:            sonata.user.profile.form.handler.default
               name:               sonata_user_profile_form
               validation_groups:  [Profile]

Подробнее о настройке можно найти в в документации к SonataUserBundle: [Advanced configuration](https://sonata-project.org/bundles/user/master/doc/reference/advanced_configuration.html)

