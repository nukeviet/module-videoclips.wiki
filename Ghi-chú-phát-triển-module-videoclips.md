# Ghi chú phát triển 4.3.04

```sql
ALTER TABLE `nv4_vi_videoclips_clip` ADD `userid` MEDIUMINT(8) UNSIGNED NOT NULL DEFAULT '0' AFTER `tid`, ADD INDEX `userid` (`userid`);
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'videoclips', 'viewtype', 'viewgrid');
INSERT INTO `nv4_config` (`lang`, `module`, `config_name`, `config_value`) VALUES ('vi', 'videoclips', 'liketool', '1');
```

# Ghi chú phát triển 4.2.02

Hiện tại module đã chuyển cấu hình config từ file sang database. Chính vì lý do này mà các bạn cần thực hiện việc cập nhật database theo công cụ tự động sau:

Bước 1: chép file video.php vào thư mục root ngang hàng với thư mục admin

Bước 2: Bạn chạy file video.php dưới dạng domain.com/video.php

Bước 3: Sau khi thực hiện xóa file video.php

# Ghi chú phát triển 4.1.02

## Chức năng comment

```php
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'perpagecomm', '5')";
$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'timeoutcomm', '360')";
 +$sql_create_module[] = "INSERT INTO " . NV_CONFIG_GLOBALTABLE . " (lang, module, config_name, config_value) VALUES ('" . $lang . "', '" . $module_name . "', 'clean_title_video', '0')"; 
```

Ví dụ:

```sql
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videos', 'perpagecomm', '5');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videos', 'timeoutcomm', '360');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videos', 'clean_title_video', '0');
```

# Xóa file thừa

```
themes\default\images\videoclips\player.swf
```

