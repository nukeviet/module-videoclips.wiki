```sql
ALTER TABLE nv4_vi_videoclips_clip
  ADD tracks mediumtext NOT NULL COMMENT 'Phụ đề dạng JSON' AFTER externalpath;
```