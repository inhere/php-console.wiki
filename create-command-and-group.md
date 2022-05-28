# 编写命令和命令组

console 支持使用 controller 形式简单快速的组织一组命令。也支持使用 command 形式构建每个独立命令。

## 编写独立命令

使用注释tag可以方便快速的定义命令的选项和参数

代码示例：

```php
<?php declare(strict_types=1);

namespace Inhere\Kite\Console\Command;

use Inhere\Console\Command;
use Inhere\Console\IO\Input;
use Inhere\Console\IO\Output;
use Inhere\Kite\Component\CliMarkdown;
use Toolkit\Cli\Color;
use function file_get_contents;

/**
 * Class MarkdownCommand
 */
class MarkdownCommand extends Command
{
    /** @var string  */
    protected static $name = 'markdown';

    /**
     * @var string
     */
    protected static $description = 'render markdown file on terminal';

    /**
     * @return string[]
     */
    public static function aliases(): array
    {
        return ['md', 'mkdown'];
    }

    /**
     * @arguments
     *   mdfile     string;The markdown file path;required
     *
     * @param  Input $input
     * @param  Output $output
     */
    protected function execute(Input $input, Output $output)
    {
        $filename = $this->flags->getArg('mdfile');

        $text = file_get_contents($filename);

        // parse content
        $md  = new CliMarkdown();
        $doc = $md->parse($text);
        $doc = Color::parseTag(rtrim($doc));

        // $output->colored("Document for the #$nameString");
        $output->writeRaw($doc);
    }
}

```

**更多使用和编写说明请查看 [创建命令](v4-create-command)**

> TIP: 创建好命令后需要注册到Application, 请继续看 **[注册命令](register-command)** 章节

## 编写命令组

**更多使用和编写说明请查看 [创建命令组](v4-create-group)**

> TIP: 创建好命令后需要注册到Application, 请继续看 **[注册命令](register-command)** 章节
