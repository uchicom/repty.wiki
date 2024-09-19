# yaml format
Top level item is resource and drawMap.
```
resource:
 imageMap:
 .
 .
 .
drawMap:
 default:
 .
 .
 .
```

## resource
Resource item have key and resouce infomation using drawMap. 
```
resource:
 ttcMap:
 ttfMap:
 imageMap: # 画像リソース
  footer: [LOGO.png] #リソースファイルから取得
 lineMap:
 fontMap:
 colorMap:
 textMap:
```
### ttcMap
* 複数のファイルを指定することが可能
```
 ttcMap:
  msgothic: [C:/Windows/Fonts/msgothic.ttc]
  msmincho: [C:/Windows/Fonts/msmincho.ttc]
```
* jar内のリソースも指定することが可能
```
 ttcMap:
  msgothic: [msgothic.ttc, true]
  msmincho: [msmincho.ttc, true]
```
### ttfMap
* 複数のファイルを指定することが可能
```
 ttfMap:
  ipagothic: [src/test/resources/ipaexg.ttf]
  ipamincho: [src/test/resources/ipaexm.ttf]
```
* jar内のリソースも指定することが可能
```
 ttfMap:
  msgothic: [ipaexg.ttf, true]
  msmincho: [ipaexm.ttf, true]
```
### imageMap
### lineMap
### fontMap
### colorMap
### textMap

## drawMap
DrawMap item have content.
```
drawMap:
 default:
  meta:
   pdRectangle: A4
   landscape: true
 page1:
 page2:
 header:
 footer:
```
### default
### otherkey
#### meta
#### dlawList
##### type
* line 線を引く
* rectangle 矩形を描く
* text テキストを出力する
* image 画像ファイルから画像を出力する
* byteImage byte配列から画像を出力する
* form 未対応
* recordString レコードリストを渡して表形式でテキストを出力する
* recordLine レコードリストを渡して表形式で罫線を出力する
* recordRectangle レコードリストを渡して表形式で外枠を出力する
* offsetString レコードリストを渡して、オフセットでテキストを出力する
* object オブジェクトのテキスト表現を出力する

##### key
##### values
寄せ
* 水平
```
0:左→L eft
1:中央→C enter
2:右→R ight
```

* 垂直
```
00下→B ottom
10中央→M iddle
20上→T op
```
* 組み合わせ
```
21→TC
```
