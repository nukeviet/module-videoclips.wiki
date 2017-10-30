Chạy lại các câu lệnh sau

```sql
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'idhomeclips', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'otherClipsNum', '16');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'playerAutostart', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'playerSkin', '');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'playerMaxWidth', '640');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'clean_title_video', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'commNum', '20');

INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'auto_postcomm', '1');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'allowed_comm', '6');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'view_comm', '6');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'setcomm', '4');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'activecomm', '1');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'emailcomm', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'adminscomm', '');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'sortcomm', '0');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'captcha', '1');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'perpagecomm', '5');
INSERT INTO nv4_config (lang, module, config_name, config_value) VALUES ('vi', 'videoclips', 'timeoutcomm', '360');
```

# Cập nhật giao diện playvideo

## Cập nhật giao diện các block

Phần này cần đối chiếu với giao diện mặc định, tuy nhiên có thể không cần làm vì block mang đặc thù của từng giao diện.

## Cập nhật detail.tpl

> Có thể không cần cập nhật trên các giao diện khác vẫn chạy được

Sửa:

```html
$("div.detailContent").append('<iframe class="detailContent clearfix" allowfullscreen="" frameborder="0" style="height: ' + a + 'px;width:' + b + 'px" src="//www.youtube.com/embed/{CODE}?rel=0&amp;controls=1{autoplay}"></iframe>');
```

Thành:

```html
$("div.detailContent").append('<div class="videoplayer"><div class="clearfix" style="height: ' + a + 'px;width:' + b + 'px;margin:0 auto;"><iframe class="detailContent clearfix" allowfullscreen="" frameborder="0" style="height: ' + a + 'px;width:' + b + 'px" src="//www.youtube.com/embed/{CODE}?rel=0&amp;controls=1{autoplay}"></iframe></div></div>');
```
