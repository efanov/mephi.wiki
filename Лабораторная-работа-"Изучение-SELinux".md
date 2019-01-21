# Цель
Изучить систему мандатного управления доступом **SELinux** (Security Enhanced Linux).

# Задачи
* Изучить назначение, состав и возможности **SELinux**.
* Изучить API, научиться писать программы, использующие **SELinux** (_в будущем_).
* Научиться создавать собственные модули безопасности (_в будущем_).

# Обзор
Расположение файлов:
* Конфигурационные файлы: `/etc/selinux/config`, `/etc/selinux/targeted/setrans.conf`.
* Политика безопасности: `/etc/selinux/targeted/policy/policy.29`.
* Расположение модулей: `/etc/selinux/targeted/modules/`.

# Задание

## Использование SELinux
1. Определите, использует ли данная программа систему SELinux, или нет. Например:

        $ ldd /bin/ls | grep selinux
        	libselinux.so.1 => /lib64/libselinux.so.1 (0x00007f13a075c000)

## Расположение в файловой системе
1. Изучите содержимое каталогов, в которых хранятся библиотеки и модули:

        $ ls -l /etc/selinux/
        $ ls -l /etc/selinux/targeted/

## Конфигурационные файлы
1. Изучите формат конфигурационного файла.

        $ vi /etc/selinux/config

## Состояние системы

Информацию о состоянии системы можно получить различными способами.

Утилита **sestatus** предназначена для просмотра состояния (статуса) системы, использующей SELinux. Она показывает информацию о том, включен ли SELinux в целом, загруженную  политику, а также в каком режиме система - режиме блокировок (enforcing mode) или режиме предупреждений (permissive mode).

1. Выведите информацию о состоянии системы с помощью команд getenforce и sestatus. 

        $ sestatus 
        SELinux status:                 enabled
        SELinuxfs mount:                /sys/fs/selinux
        SELinux root directory:         /etc/selinux
        Loaded policy name:             targeted
        Current mode:                   enforcing
        Mode from config file:          enforcing
        Policy MLS status:              enabled
        Policy deny_unknown status:     allowed
        Max kernel policy version:      28
        $ getenforce
        Enforcing
        $ cat /sys/fs/selinux/enforce
        1

1. Изучите различные режимы работы SELinux: disabled, permissive, enforcing. Для этого изменяйте конфигурационный файл /etc/selinux/config, перезагружайтесь и наблюдайте изменения.

1. Изучите способы изменения режима работы SELinux: setenforce 1, echo 1 > /sys/fs/selinux/enforce.
1. Изучите параметры сборки ядра (CONFIG_SECURITY_SELINUX_DEVELOP, CONFIG_SECURITY_SELINUX_BOOTPARAM).

## Политика безопасности

1. Выведите информацию о политике безопасности.

Утилита **seinfo** позволяет пользователю выполнять запросы к компонентам базы данных политики SELinux.

        # seinfo 
        
        Statistics for policy file: /sys/fs/selinux/policy
        Policy Version & Type: v.28 (binary, mls)
        
        Classes:            85    Permissions:       257
        Sensitivities:       1    Categories:       1024
        Types:            4634    Attributes:        364
        Users:               8    Roles:              15
        Booleans:          302    Cond. Expr.:       353
        Allow:           97434    Neverallow:          0
        Auditallow:        152    Dontaudit:        8522
        Type_trans:      18473    Type_change:        74
        Type_member:        47    Role allow:         31
        Role_trans:        416    Range_trans:      5669
        Constraints:       103    Validatetrans:       0
        Initial SIDs:       27    Fs_use:             28
        Genfscon:          101    Portcon:           579
        Netifcon:            0    Nodecon:             0
        Permissives:         1    Polcap:              2

## Управление файлами

1. Изучите классы объектов файловой системы. Выведите информацию о классе **file** и видах доступа. Сколько видов доступа?

        # seinfo -cfile -x
        file
           append
        ...

1. Выведите информацию для классов **dir**, **blk_file**, **chr_file**, **lnk_file**, **fifo_file**, **sock_file**, **filesystem**.

1. Определение контекстов с помощью регулярных выражений. Файлы /etc/selinux/targeted/contexts/files/file_contexts.*. Изучите список регулярных выражений, задающих контесты безопасности файлов.

        # cat /etc/selinux/targeted/contexts/files/file_contexts.homedirs

1. Выведите список регулярных выражений:

        # semanage fcontext -l
        Контекст файла SELinux                     тип                Контекст
        
        /.*                                        all files          system_u:object_r:default_t:s0 
        /[^/]+                                     regular file       system_u:object_r:etc_runtime_t:s0 
        /a?quota\.(user|group)                     regular file       system_u:object_r:quota_db_t:s0 
        /mnt(/[^/]*)?                              symbolic link      system_u:object_r:mnt_t:s0 
        /mnt(/[^/]*)?                              directory          system_u:object_r:mnt_t:s0 
        ...

1. Изучите назначение контекста файлам. Наследование по умолчанию. Создайте новый файл. Определите его контекст. Определите контекст каталога, в котором был создан файл.

## Переход типа

1. Изучите правила перехода типа для файлов на примере web-сервера.

        $ sesearch -T -s httpd_t -t var_log_t
        Found 1 semantic te rules:
           type_transition httpd_t var_log_t : file httpd_log_t; 
        $ sesearch -T -s httpd_t -t tmp_t
        Found 4 semantic te rules:
           type_transition httpd_t tmp_t : file httpd_tmp_t; 
           type_transition httpd_t tmp_t : dir httpd_tmp_t; 
           type_transition httpd_t tmp_t : lnk_file httpd_tmp_t; 
           type_transition httpd_t tmp_t : sock_file httpd_tmp_t; 
        
        Found 2 named file transition filename_trans:
        type_transition httpd_t tmp_t : file krb5_host_rcache_t "HTTP_48"; 
        type_transition httpd_t tmp_t : file krb5_host_rcache_t "HTTP_23";

## Переход домена

Условия для выполнения перехода домена (на примере смены пользователем своего пароля командой passwd):
1. Новый домен процесса имеет право доступа **entrypoint** к типу исполняемого файла. Пример:

        allow passwd_t passwd_exec_t : file entrypoint;

2. Текущий домен процесса имеет право **execute** к типу файла, который является точкой входа (entry point). Пример:

        allow user_t passwd_exec_t : file {getattr execute};

3. Текущий домен процесса имеет право **transition** к новому домену. Пример:

        allow user_t passwd_t : process transition;

## Работа с файлами

1. Копирование и перемещение файла внутри и за пределы файловой системы.
1. Контекст файловой системы. Назначение контекста при монтировании файловой системы. Опиции команды mount: context и defcontext.
1. Изменение контекста файла. Временное изменение контекста файла. [Команда chcon](https://docs.fedoraproject.org/ru-RU/Fedora/13/html/Security-Enhanced_Linux/sect-Security-Enhanced_Linux-Working_with_SELinux-SELinux_Contexts_Labeling_Files.html).
1. Резервные копии. Сохранение и восстановление расширенных атрибутов.
1. Изменение контекста файла (постоянное). Команда [semanage fcontext](https://docs.fedoraproject.org/ru-RU/Fedora/13/html/Security-Enhanced_Linux/sect-Security-Enhanced_Linux-SELinux_Contexts_Labeling_Files-Persistent_Changes_semanage_fcontext.html).
1. [Переключатели](https://docs.fedoraproject.org/ru-RU/Fedora/13/html/Security-Enhanced_Linux/sect-Security-Enhanced_Linux-Working_with_SELinux-Booleans.html) (booleans). Команды setsebool, getsebool, semanage boolean.

## Аудит

Подсистема AVC (Access Vector Cache). 
Пример: ausearch -m avc -ts recent. 
Правило dontaudit. 
Пример: seinfo | grep -E '(dontaudit|allow)'.
Команда audit2allow.

# Литература
1. [Документация по SELinux на русском языке](https://docs.fedoraproject.org/ru-RU/Fedora/13/html/Security-Enhanced_Linux/index.html)
1. [Видеолекция по SELinux](https://www.youtube.com/watch?v=JZH42p6d8_A)
1. [Официальный сайт SELinux](https://selinuxproject.org/page/Main_Page)
1. [SELinux HowTos](https://wiki.centos.org/HowTos/SELinux)
1. [SECURITY ENHANCED LINUX FOR MERE MORTALS](http://people.redhat.com/tcameron/Summit2015/selinux/cameron-selinux-summit_2015.pdf) [видео](https://www.youtube.com/watch?v=cNoVgDqqJmM)
1. [Demystifying SELinux: WTF is it saying?](https://conferences.oreilly.com/oscon/oscon2013/public/schedule/detail/29473)
1. [Demystifying SELinux Part II: Who’s Policy Is It Anyway?](http://conferences.oreilly.com/oscon/oscon2014/public/schedule/detail/34773) [видео](https://www.youtube.com/watch?v=3YMSG-lfPfg)
1. [SELinux Sandbox](https://people.redhat.com/tscherf/articles/lm_en_selinux.pdf)
1. [SELinux Coloring Book](https://people.redhat.com/duffy/selinux/selinux-coloring-book_A4-Stapled.pdf) ([в виде статьи](https://opensource.com/business/13/11/selinux-policy-guide))
