```
[domain]
user = domain
group = users
listen = /run/php-fpm/domain.sock
listen.owner = apache
listen.group = apache
listen.mode = 0666
pm = dynamic
pm.max_children = 10
pm.start_servers = 4
pm.min_spare_servers = 2
pm.max_spare_servers = 6
chdir = /
php_admin_value[memory_limit] = 256M
```