Commit https://github.com/nukeviet/module-videoclips/commit/7009b3fb7e4c6bfa48cbfc54a153e3dbb300db5e

```sql
ALTER TABLE nv4_vi_videoclips_clip
  ADD tracks mediumtext NOT NULL COMMENT 'Phụ đề dạng JSON' AFTER externalpath;
```

### Cập nhật giao diện

**themes/ten_theme/modules/videoclips/block_slide_list_video.tpl** và **themes/ten_theme/modules/videoclips/block_video.tpl**

- Thẻ iframe thêm vào ` title="{ROW.title}"`, src thêm `{YOUTUBE_PARAMS}`
- Phần khởi tạo jwplayer thêm sau `file: "{DETAILCONTENT.filepath}"` dòng `tracks: {DETAILCONTENT.tracks_json},`

**themes/ten_theme/modules/videoclips/detail.tpl**

Tìm
```html
            file: "{DETAILCONTENT.filepath}",
```
Thêm sau đó
```html
            tracks: {DETAILCONTENT.tracks_json},
```

Sửa
```html
        $("div.detailContent").append('<div class="videoplayer"><div class="clearfix" style="height: ' + a + 'px;width:' + b + 'px;margin:0 auto;"><iframe class="detailContent clearfix" allowfullscreen="" frameborder="0" style="height: ' + a + 'px;width:' + b + 'px" src="//www.youtube.com/embed/{CODE}?rel=0&amp;controls=1{autoplay}"></iframe></div></div>');
```
Thành
```html
        $("div.detailContent").append('<div class="videoplayer"><div class="clearfix" style="height: ' + a + 'px;width:' + b + 'px;margin:0 auto;"><iframe title="{DETAILCONTENT.title}" class="detailContent clearfix" allowfullscreen="" frameborder="0" style="height: ' + a + 'px;width:' + b + 'px" src="//www.youtube.com/embed/{CODE}?rel=0&amp;controls=1{YOUTUBE_PARAMS}{autoplay}"></iframe></div></div>');
```

**themes/ten_theme/modules/videoclips/main.tpl**

Tìm
```html
        file: "{DETAILCONTENT.filepath}",
```
Thêm sau đó
```html
        tracks: {DETAILCONTENT.tracks_json},
```

Sửa
```html
    $("div.detailContent").append('<div class="videoplayer"><div class="clearfix" style="height: ' + a + 'px;width:' + b + 'px;margin:0 auto;"><iframe class="detailContent clearfix" allowfullscreen="" frameborder="0" style="height: ' + a + 'px;width:' + b + 'px" src="//www.youtube.com/embed/{CODE}?rel=0&amp;controls=1{autoplay}"></iframe></div></div>');
```
Thành
```html
    $("div.detailContent").append('<div class="videoplayer"><div class="clearfix" style="height: ' + a + 'px;width:' + b + 'px;margin:0 auto;"><iframe title="{DETAILCONTENT.title}" class="detailContent clearfix" allowfullscreen="" frameborder="0" style="height: ' + a + 'px;width:' + b + 'px" src="//www.youtube.com/embed/{CODE}?rel=0&amp;controls=1{YOUTUBE_PARAMS}{autoplay}"></iframe></div></div>');
```