# Цель
Изучить систему мандатного управления доступом SELinux (Security Enhanced Linux).

# Задачи
* Изучить назначение, состав и возможности SELinux.
* Изучить API, научиться писать программы, использующие SELinux (_в будущем_).
* Научиться создавать собственные модули безопасности (_в будущем_).

# Обзор
Расположение файлов:
* Конфигурационные файлы: `/etc/selinux/config`, `/etc/selinux/targeted/setrans.conf`.
* Политика безопасности: `/etc/selinux/targeted/policy/policy.29`.
* Расположение модулей: `/etc/selinux/targeted/modules/`.

# Задание

## Определение SELinux-aware программ

Все программы можно условно поделить на те, которые используют SELinux (т.н. SELinux-aware), и те, которые даже не подозревают, что выполняются в системе с работающим SELinux.

Чтобы понять, использует ли данная программа систему SELinux, или нет, нужно определить, была ли программа динамически слинкована с библиотекой libselinux. Это можно сделать двумя способами:

```
$ readelf -d /bin/ls | grep selinux
 0x0000000000000001 (NEEDED)             Shared library: [libselinux.so.1]
$ ldd /bin/ls | grep selinux
	libselinux.so.1 => /lib64/libselinux.so.1 (0x00007f67344c5000)
```

## Расположение в файловой системе

1. Изучите содержимое каталогов, в которых хранятся библиотеки и модули:

        $ ls -l /etc/selinux/
        $ ls -l /etc/selinux/targeted/

## Контексты безопасности

1. Изучите контекст безопасности пользователя:

        $ id -Z
        unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023

1. Изучите контексты безопасности некоторых важных программ и конфигурационных файлов:

        $ ls -Z /etc/passwd /etc/group /etc/shadow
        system_u:object_r:passwd_file_t:s0 /etc/group
        system_u:object_r:passwd_file_t:s0 /etc/passwd
             system_u:object_r:shadow_t:s0 /etc/shadow
        $ ls -Z /etc/login.defs /etc/sudoers
        system_u:object_r:etc_t:s0 /etc/login.defs
        system_u:object_r:etc_t:s0 /etc/sudoers
        $ ls -Z /usr/bin/passwd 
        system_u:object_r:passwd_exec_t:s0 /usr/bin/passwd
        $ ls -Z /usr/sbin/useradd 
        system_u:object_r:useradd_exec_t:s0 /usr/sbin/useradd

Обратите внимание на то, что файлам /etc/passwd и /etc/shadow присвоены разные типы!

1. Контексты безопасности файлов хранятся в расширенных атрибутах (extended attributes) (структура [struct ext4_xattr_entry](https://elixir.bootlin.com/linux/v4.18/source/fs/ext4/xattr.h#L44)) файловой системы ext4 в пространстве **security.selinux**:

        $ getfattr -n security.selinux /etc/passwd
        getfattr: Removing leading '/' from absolute path names
        # file: etc/passwd
        security.selinux="system_u:object_r:passwd_file_t:s0"

1. Изучите контексты безопасности некоторых системных процессов:

        $ ps Zaux
        LABEL                           USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
        ...
        system_u:system_r:init_t:s0     root         1  0.0  0.1 194328  5300 ?        Ss   апр19   0:06 /usr/lib/systemd/systemd --switched-root --sys
        ...
        system_u:system_r:auditd_t:s0   root      4566  0.0  0.0  55520   536 ?        S<sl апр19   0:00 /sbin/auditd
        ...
        system_u:system_r:systemd_logind_t:s0 root 4640 0.0  0.0  26452  1700 ?        Ss   апр19   0:01 /usr/lib/systemd/systemd-logind
        ...

1. Изучите информацию, которую предоставляет файловая система /proc:

        $ ls /proc/$$/attr

1. Изучите контекст безопасности процесса, в котором выполняется программа смены пароля пользователя. Для этого в одном терминале запустите программу passwd, а в другом выполните:

        $ ps Z $(pgrep passwd)
        LABEL                               PID TTY      STAT   TIME COMMAND
        unconfined_u:unconfined_r:passwd_t:s0-s0:c0.c1023 76307 pts/2 S+   0:00 passwd

1. Изучите контексты безопасности некоторых сетевых портов:

        # netstat -tnlpZ
        Active Internet connections (only servers)
        Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name     Security Context                                 
        tcp6       0      0 :::80                   :::*                    LISTEN      717/httpd            system_u:system_r:httpd_t:s0

## Состояние SELinux

Информацию о состоянии SELinux можно получить различными способами.

Утилита **sestatus** выводит информацию о режиме работы SELinux, о текущей политике безопасности, об основных каталогах.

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

1. Изучите различные режимы работы SELinux: disabled, permissive, enforcing. Для этого изменяйте конфигурационный файл /etc/selinux/config, перезагружайте систему и наблюдайте изменения.

1. Изучите способы изменения режима работы SELinux: setenforce 1, echo 1 > /sys/fs/selinux/enforce.

1. Изучите параметры сборки ядра (CONFIG_SECURITY_SELINUX_DEVELOP, CONFIG_SECURITY_SELINUX_BOOTPARAM).

## Переключатели (booleans)

1. Изучите переключатели web-сервера:

        $ getsebool -a | grep httpd
        ...
        httpd_enable_homedirs --> off
        httpd_read_user_content --> off
        ...

## Политика безопасности и классы объектов

Утилита **seinfo** выводит информацию о политике безопасности, о классах объектов и видах доступа.

1. Выведите общую информацию о политике безопасности.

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

1. Изучите классы объектов файловой системы. Выведите информацию о классе **file** и поддерживаемых видах доступа. 

_Сколько видов доступа?_

#### для старых версий

        # seinfo -cfile -x
        file
           append
        ...

#### для Fedora 31

```sh
# seinfo --class | grep file
   blk_file
   chr_file
   fifo_file
   file
   filesystem
   lnk_file
   sock_file
# seinfo --class file -x

Classes: 1
   class file
inherits file
{
	execute_no_trans
	execmod
	open
	audit_access
	entrypoint
}
# seinfo --common file -x

Commons: 1
   common file
{
	setattr
	append
	swapon
	execute
	lock
	quotaon
	unlink
	write
	read
	getattr
	rename
	relabelto
	mounton
	map
	ioctl
	link
	relabelfrom
	create
}
```

1. Изучите виды доступа для других классов: **dir**, **blk_file**, **chr_file**, **lnk_file**, **fifo_file**, **sock_file**, **filesystem**.

1. Сравните виды доступа классов **file** и **dir**.

```sh
$ seinfo | grep 'Policy Version'
Policy Version:             32 (MLS enabled)
$ seinfo -c file -x

Classes: 1
   class file
inherits file
{
	entrypoint
	execute_no_trans
}
$ seinfo -c dir -x

Classes: 1
   class dir
inherits file
{
	add_name
	search
	remove_name
	reparent
	rmdir
}
$ seinfo --common file -x

Commons: 1
   common file
{
	swapon
	relabelto
	map
	quotaon
	execmod
	lock
	append
	audit_access
	setattr
	ioctl
	mounton
	link
	execute
	rename
	relabelfrom
	read
	create
	write
	unlink
	getattr
	open
}

```

## Управление контекстами безопасности файлов

Утилита **semanage** предназначена для управления политикой безопасности (контекстами файлов и сетевых портов, буленами, пользователями и ролями и др.).

1. Определение контекстов с помощью регулярных выражений. Файлы /etc/selinux/targeted/contexts/files/file_contexts.*. Изучите список регулярных выражений, задающих контесты безопасности файлов.

        $ grep 'httpd_.*_t' /etc/selinux/targeted/contexts/files/file_contexts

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
1. Копирование и перемещение файла внутри и за пределы файловой системы.
1. Контекст файловой системы. Назначение контекста при монтировании файловой системы. Опции команды mount: context и defcontext.
1. Изменение контекста файла. Временное изменение контекста файла. [Команда chcon](https://docs.fedoraproject.org/ru-RU/Fedora/13/html/Security-Enhanced_Linux/sect-Security-Enhanced_Linux-Working_with_SELinux-SELinux_Contexts_Labeling_Files.html).
1. Резервные копии. Сохранение и восстановление расширенных атрибутов.
1. Изменение контекста файла (постоянное). Команда [semanage fcontext](https://docs.fedoraproject.org/ru-RU/Fedora/13/html/Security-Enhanced_Linux/sect-Security-Enhanced_Linux-SELinux_Contexts_Labeling_Files-Persistent_Changes_semanage_fcontext.html).

## Переходы

Утилита **sesearch** выводит информацию о правилах политики безопасности.

### Переход типа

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
        
### Переход домена

Рассмотрим механизм перехода (изменения) домена на примере смены пользователем своего пароля с помощью команды **passwd**.

#### Разрешение процессу в домене **passwd_t** изменить файл с типом **shadow_t**

        $ sesearch --allow --source passwd_t --target shadow_t --class file
        allow passwd_t shadow_t:file { append create getattr ioctl link lock map open read relabelfrom relabelto rename setattr unlink write };

#### Условия для выполнения перехода домена

1. Новый домен процесса имеет право **entrypoint** к типу исполняемого файла (запускаемой программы). Пример:

        # sesearch -A -s passwd_t -t passwd_exec_t -c file
           allow passwd_t passwd_exec_t:file { entrypoint execute getattr ioctl lock map open read };

2. Текущий домен процесса имеет право **execute** к типу файла, который является точкой входа (entry point). Пример:

        # sesearch -A -s unconfined_t -t passwd_exec_t -c file
           allow unconfined_t passwd_exec_t:file { execute execute_no_trans getattr ioctl map open read };

3. Текущий домен процесса имеет право **transition** к новому домену. Пример:

        # sesearch -A -s unconfined_t -t passwd_t -c process
           allow unconfined_t passwd_t:process transition;

#### Инициирование перехода домена по умолчанию

        $ sesearch --type_trans -s unconfined_t -t passwd_exec_t
        type_transition unconfined_t passwd_exec_t:process passwd_t;

## Аудит

Подсистема AVC (Access Vector Cache). 
Пример: ausearch -m avc -ts recent. 
Правило dontaudit. 
Пример: seinfo | grep -E '(dontaudit|allow)'.
Команда audit2allow.

# ausearch -m avc,user_avc,selinux_err -ts recent


# Источники
1. [Документация по SELinux на русском языке](https://docs.fedoraproject.org/ru-RU/Fedora/13/html/Security-Enhanced_Linux/index.html)
1. [Видеолекция по SELinux](https://www.youtube.com/watch?v=JZH42p6d8_A)
1. [Официальный сайт SELinux](https://selinuxproject.org/page/Main_Page)
1. [SELinux HowTos](https://wiki.centos.org/HowTos/SELinux)
1. [SECURITY ENHANCED LINUX FOR MERE MORTALS](http://people.redhat.com/tcameron/Summit2015/selinux/cameron-selinux-summit_2015.pdf) [видео](https://www.youtube.com/watch?v=cNoVgDqqJmM)
1. [Demystifying SELinux](https://github.com/dpquigl/demystifying-selinux/tree/master), [видео](https://www.youtube.com/watch?v=3YMSG-lfPfg)
1. [SELinux Sandbox](https://people.redhat.com/tscherf/articles/lm_en_selinux.pdf)
1. [SELinux Coloring Book](https://people.redhat.com/duffy/selinux/selinux-coloring-book_A4-Stapled.pdf) ([в виде статьи](https://opensource.com/business/13/11/selinux-policy-guide))
1. http://man7.org/linux/man-pages/man8/selinux.8.html
1. http://man7.org/linux/man-pages/man8/sestatus.8.html
1. http://man7.org/linux/man-pages/man8/setenforce.8.html
1. http://man7.org/linux/man-pages/man8/getenforce.8.html
1. http://man7.org/linux/man-pages/man8/semanage-fcontext.8.html
1. http://man7.org/linux/man-pages/man8/restorecon.8.html
1. http://man7.org/linux/man-pages/man1/chcon.1.html
1. http://man7.org/linux/man-pages/man8/booleans.8.html
1. http://man7.org/linux/man-pages/man8/getsebool.8.html
1. http://man7.org/linux/man-pages/man8/setsebool.8.html
1. http://man7.org/linux/man-pages/man8/semanage-boolean.8.html
1. http://man7.org/linux/man-pages/man8/semanage-login.8.html
1. http://man7.org/linux/man-pages/man8/semanage-user.8.html
1. http://man7.org/linux/man-pages/man1/audit2why.1.html
1. http://man7.org/linux/man-pages/man8/ausearch.8.html
