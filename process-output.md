# 进度展示

## 自定义的动态文本输出

使用 `Show::dynamicTxt()/$output->dynamicTxt()`

![show-progress-txt](https://raw.githubusercontent.com/inhere/php-console/master/docs/screenshots/show-dynamic-text.gif)

## 简单的文本进度输出

使用 `Show::progressTxt()/$output->progressTxt()`

![show-progress-txt](https://raw.githubusercontent.com/inhere/php-console/master/docs/screenshots/show-progress-txt.gif)

## 简单的进度条输出

使用 `Show::progressBar()/$output->progressBar()`

```php
public static function progressBar(int $total, array $opts = [])
```

示例代码：

```php
$total = 120;
$bar = Show::progressBar($total, [
    'msg' => 'Msg Text',
    'doneChar' => '#'//  ♥ ■ ☺ ☻ = # Windows 环境下不要使用特殊字符，否则会乱码
]);
echo "Progress:\n";

$i = 0;
while ($i <= $total) {
     $bar->send(1);// 发送步进长度，通常是 1
     usleep(50000);
     $i++;
}
```

![show-progress-bar](https://raw.githubusercontent.com/inhere/php-console/master/docs/screenshots/show-progress-bar.gif)

