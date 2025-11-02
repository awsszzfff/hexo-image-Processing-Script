# hexo-image-Processing-Script
处理 hexo 图片附件相对引用问题

md 笔记目录结构为：

```text
content/
└── 文件夹1/
    └── 笔记1文件夹/
        ├── 笔记1.md
        └── attachments/	# 或img
            └── 1.png
└── 文件夹2/
    └── 笔记2文件夹/
        ├── 笔记2.md
        └── attachments/	# 或img
            └── 1.png
```

图片引用方式为：

```text
![xxx](attachments/1.png)
![xxx](img/1.png)
![[attachments/1.png]]
```

将 scripts 目录放入 hexo 博客项目根目录即可。
