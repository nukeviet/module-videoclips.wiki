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
