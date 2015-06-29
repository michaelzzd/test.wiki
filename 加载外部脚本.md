为HTML添加脚本由两种方法：
加载外部脚本
添加嵌入脚本

加载外部脚本
<body>
…
<script src="behavior.js"></script>
</body>

<head>
…
<link rel="stylesheet" href="base.css" />
<script src="behavior.js"></script>
</head>
加载脚本的位置和顺序很重要，最佳实践是第一种方法，在</body>结束前加载外部脚本，另外尽量避免在<head>中加载脚本，如果不可避免，也建议在CSS后加载脚本。

添加嵌入脚本
<body>
…

<script>
/*
JavaScript脚本在这里
*/
</body>
直接在HTML页面中写入JS代码，同样在</body>结束前嵌入脚本。
