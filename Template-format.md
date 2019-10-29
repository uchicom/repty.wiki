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
### ttfMap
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
* line
* rectangle
* text
* image
* form
* recordString
* recordLine
* recordRectangle
* offsetString
* object

##### key
##### values
