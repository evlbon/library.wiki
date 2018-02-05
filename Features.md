+ Implementation of Users–Cards and Documents

+ Addition and deletion of documents

+ Moreover, you can add and delete articles from console using (WIP)

```shell
meteor mongo

db.journal_article.insert({title: "<Name of Article>", editor: "<name of editor>"})

db.journal_article.remove(db.journal_article.findOne({title: "<Name of Article>"}))
```


***
> Go back to [Home](https://github.com/laser4622/library/wiki)