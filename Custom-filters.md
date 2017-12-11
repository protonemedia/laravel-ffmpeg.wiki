Custom filters can be applied by passing in an array or a serie of strings to the `addFilter` method.

```php
FFMpeg::fromDisk('images')
    ->open('image%04d.jpg')
    ->addFilter('-r', 60)
    ->addFilter(['-f', 'image2'])
```