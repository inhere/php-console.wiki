# 更多功能说明

## 为整个group添加公共选项

如果在这个group的多个子命令中有许多相同的命令选项。
此时，你可以为整个group添加公共选项，这些选项将会在每个命令的帮助信息里显示。

```php
class MyController extend \Inhere\Console\Controller
{
	/**
     * @return array
     */
    protected function groupOptions(): array
    {
        return [
            '-c, --common' => 'This is a common option for all sub-commands',
        ];
    }
}
```

## 注释中使用变量替换

相信在前面的文档中已经看到过类似：

```php
 @usage {command} [arg ...] [--opt ...]
OR
 @usage {fullCommand} [arg ...] [--opt ...]
```

其中的 `{command}` `{fullCommand}` 就是可替换变量，在渲染时，会被自动替换为对应的值。

### 增加自定义变量

- 方式一

```php
protected function annotationVars(): array
{
     return \array_merge(parent::annotationVars(), [
         'myVar' => 'value',
     ]);
}
```

- 方式二

在 init 方法里，调用 `addAnnotationVar`

```php
    protected function init()
    {
        parent::init();

        $this->addAnnotationVar('myVar', 'value');
    }
```

