# Ghi chú phát triển 4.2.02

# Ghi chú phát triển 4.1.02

## Chức năng comment

```php
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'perpagecomm', '5')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'timeoutcomm', '360')";
```

Ví dụ:

```sql
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videos', 'perpagecomm', '5');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videos', 'timeoutcomm', '360');
```

# Xóa file thừa

```
themes\default\images\videoclips\player.swf
```

