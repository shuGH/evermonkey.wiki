## やりたいこと

* タグをFrontMatterの形式である `[tag1, tag2]` 表記に対応させる
	* [gray-matter - npm](https://www.npmjs.com/package/gray-matter)を使えばOK
* 従来の `tag1, tag2` も併用できるように 
* extension.ts l.63でパースしている
* その下のgenMetaHeader()でフォーマットに流し込んでいる