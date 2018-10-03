# purpose
* pdfテンプレートを手軽に利用するためのもの。
* 大量のpdfを出力するためのもの。
* 既存のpdfから生成するためのもの。
* 編集内容を画像で確認するためのもの。

# goal
* 画像出力ok
* 線出力(ページ内繰り返し、可変)ok
* 矩形出力(繰り返し、可変)ok
* 文字列出力(繰り返し)ok
* 高速pdf生成(10ページ、500msec以内、1:テンプレートのみ、2:文字列置換,3)
* スレッドセーフ
* 共通テンプレート(ヘッダやフッタなど)ok
* 文字列の縦寄せ、横寄せok
* 矩形塗りつぶしok、繰り返し未対応
* 文字列改行ok、英字スペース改行未対応
* ビューア
* リバースジェネレーター

# howto
<pre>
Repty repty = new Repty("template.yaml");  
#font load
repty.init();  

repty.createPage();  

save
</pre>
# template format
<pre>ref:
 imageMap:
 lineMap:
 fontMap:
 colorMap:
 textMap:
drawMap:
 default:
  meta:
   pdRectangle: A4
  dlawList:
   - type:
   - key:
   - values:
      - []
      - []
 page1:
</pre>
# dipendency library
* [pdfbox](https://pdfbox.apache.org)
* [snakeyaml](https://bitbucket.org/asomov/snakeyaml/wiki/Documentation)