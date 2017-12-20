Welcome to the D3js wiki!
# D3.js란
### * 주어진 데이터를 시각적으로 표현하는 자바스크립트 라이브러리
### * D3.js 갤러리 [D3.js 갤러리](https://github.com/d3/d3/wiki/Gallery)
### * D3.js 홈페이지 [D3js.org](https://www.d3js.org)
### * D3.js는 그래프를 그리는 기능이 아니라 데이터를 처리하여 어디에 그릴 것인가를 좌표나 넓이 등으로 반환
### * html의 DOM 요소, SVG 요소, Canvas 요소를 이용하여 그래프를 그림

## 지원 브라우저
### * IE9.0 이상
### * Firefox 4 이상
### * Safari 5 이상
### * 구글 크롬 모든 버전

# D3.js에서 활용 가능한 데이터
### * tsv
### * csv 
### * json (javascript object notation)
### * html / txt...
### * svg / xml

# HTML5 기반의 데이터 시각화하기
## 1. CSV 형식 파일 불러오기
### <!DOCTYPE html>
### <html lang="ko">
### <head>
### <meta charset="utf-8">
### <title> csv 파일 불러오기 </title>
### </head>
### <body>
### <script type = "text/javascript">
###    d3.csv("cook.csv", function(data){
###           console.log(data);});
### </script>
### </body>
### </html>

