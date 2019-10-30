# About
* This library output pdf by using snakeyaml and pdfbox.

# Purpose
* pdfテンプレートを手軽に利用するためのもの。
* 大量のpdfを出力するためのもの。

# Goal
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
* TTCフォント指定(ファイル、リソース) done
* TTFフォント指定(ファイル、,リソース)done
* 線種指定
* ${変数名}置換 done
* メモリ画像出力 done 

# How to
```
// PDDocument new
try (PDDocument document = new PDDocument() {
  // Yaml new
  Yaml yaml = new Yaml();
  Template template = yaml.loadAs(new String(Files.readAllBytes(new File(args[0]).toPath())), Template.class);
  // Repty new 
  Repty repty= new Repty(document, template);
  // common page config
  repty.addKey("default");
  for (int i = 0; i < 10; i++) {
    // font load
    repty.init(); // なくすためにはpdfboxの改修が必要、そのうちやる。
    // page1
    repty.addKey("page1");
    PDPage page1 = yamlPdf.createPage(paramMap);
    // page2
    repty.changeKey("page1", "page2");
    PDPage page2 = yamlPdf.createPage(paramMap);
    // remove page config
    repty.removeKey("page2");

    // pddocument save
    document.save(fos);
    // remove all page
    repty.removeAllPage();
  }
  repty.close();
}
  
```
# [Template format](https://github.com/uchicom/repty/wiki/Template-format) (editing)
```
resource:
 imageMap: # 画像リソース
  footer: [LOGO.png] #リソースファイルから取得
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
   - type: image # 画像埋め込み
     key: footer # 画像リソース名
     values: # どこにどうやってうめこむか
      - [20,30] # x1=20,y1=30
      - [20,30,40,50] # x1=20,y1=30,x2=40,y2=50
```


# Dependency library
* [pdfbox](https://pdfbox.apache.org)
* [snakeyaml](https://bitbucket.org/asomov/snakeyaml/wiki/Documentation)

# [Development policy](https://github.com/uchicom/repty/wiki/Development-policy)