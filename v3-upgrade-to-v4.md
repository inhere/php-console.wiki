## v3升级到v4

- PHP 版本需要 `7.3+`

大部分都是兼容的，唯有选项参数的解析、绑定变动较大。之前获取输入参数、选项都是通过 Input 对象，v4 重构了选项参数的解析。

- 提供了新的 `FlagsParser` 对象来解析和管理输入的选项参数。
- 方法注释的 `@options` `@arguments` 功能增强；
  - 支持设置数据类型，不设置默认为 `string`
  - 支持设置是否必须 `required`
- 只需通过 `FlagsParser` 的 `getOpt()` `getArg()` 获取选项、参数值
  - 输入的值在解析绑定时就已经根据设置的类型自动格式化了
  - 不在需要原来的通过 `input->getXXXOpt()` 等各种手动格式化类型的方法

v4示例：

```php

    /**
     * show next execution datetime for an cron expression.
     *
     * @arguments
     *  expression      string;The cronTab expression. eg: `20 10 * * *`;required
     *
     * @options
     *  -n, --next      int;Show next number exec datetime. default number is 3.
     *  -p, --prev      bool;Show previsions exec datetime
     *
     * @param FlagsParser $fs
     * @param Output $output
     *
     * @throws Exception
     */
    public function someCommand(FlagsParser $fs, Output $output): void
    {
        $expr = $fs->getArg('expression'); // will get string value
        $prev = $fs->getOpt('prev'); // will get bool value

        $nextNum  = $fs->getOpt('next', 3); // will get int value

        $output->colored('Cron Expression: ' . $expr);
    }
```