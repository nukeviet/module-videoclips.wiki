## Thêm cấu hình tỷ lệ video riêng

```sql
ALTER TABLE `nv4_vi_videoclips_hit` ADD ratio_w_h varchar(10) NOT NULL DEFAULT '' COMMENT 'Tỉ lệ khung hình tùy chọn' AFTER broken;
```
