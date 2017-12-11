This is supported by the underlying driver:
https://github.com/PHP-FFMpeg/PHP-FFMpeg#transcoding

```php
$format = new \FFMpeg\Format\Video\X264;
$format->on('progress', function($video, $format, $percentage) {
    echo "$percentage % transcoded";
});
```

For HLS exports:

```php
$exporter = FFMpeg::open('steve_howe.mp4')
    ->exportForHLS()
    ->onProgress(function ($percentage) {
        echo "$percentage % transcoded";
    });
```
