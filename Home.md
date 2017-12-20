Welcome to the D3js wiki!
### D3.js란
##### * 주어진 데이터를 시각적으로 표현하는 자바스크립트 라이브러리
##### * D3.js 갤러리 [D3.js 갤러리](https://github.com/d3/d3/wiki/Gallery)
##### * D3.js 홈페이지 [D3js.org](https://www.d3js.org)
##### * D3.js는 그래프를 그리는 기능이 아니라 데이터를 처리하여 어디에 그릴 것인가를 좌표나 넓이 등으로 반환
##### * html의 DOM 요소, SVG 요소, Canvas 요소를 이용하여 그래프를 그림

#### 지원 브라우저
##### * IE9.0 이상
##### * Firefox 4 이상
##### * Safari 5 이상
##### * 구글 크롬 모든 버전

### D3.js에서 활용 가능한 데이터
##### * tsv
##### * csv 
##### * json (javascript object notation)
##### * html / txt...
##### * svg / xml

### HTML5 기반의 데이터 시각화하기
#### 1. CSV 형식 파일 불러오기
##### '<!DOCTYPE html>'
##### '<html lang="ko">'
##### '<head>'
##### '<meta charset="utf-8">'
##### '<title> csv 파일 불러오기 </title>'
##### '</head>'
##### '<body>'
##### '<script type = "text/javascript">'
##### '   d3.csv("./cook.csv", function(data){'
##### '          console.log(data);});'
##### '</script>'
##### '</body>'
##### '</html>'

#### 2. Json 형식 파일 불러오기
##### Json: Javascript Object Notation
##### (속성-값) 쌍으로 이루어진 데이터 오브젝트를 전달하기 위해 인간이 읽을 수 있는 텍스트를 사용하는 개방형 표준 포맷
##### 비동기 브라우저-서버 통신(AJAX)을 위한 주요 데이터 포맷
##### XML(AJAX가 사용)을 대체함
##### 인터넷에서 자료를 주고받을 때 그 자료를 표현하는 방법
##### 
#### JSON 특징
##### *자바스크립트로부터 파생
##### *자료의 종류에 제한이 없음
##### *프로그래밍 언어나 플랫폼에 독립적으로 사용할 수 있음 (서로 다른 시스템 사이에서 객체 교환에 용이함)
##### *구문분석 및 JSON 데이터 생성을 위한 코드는 수많은 프로그래밍 언어에서 쉽게 이용 가능
##### * 텍스트로 이루어져 있어 읽고 쓰기 쉬움
'
#### JSON 장점
##### *Javascript에서 eval 명령으로 곧바로 사용 가능
##### *eval 명령은 외부에서 악성 코드가 유입될 가능성 있음
##### * 최신 웹 브라우저에 내장된 JSON 전용 파서 기능을 사용하는 것이 안전하고 빠름

#### JSON 예제 (hong.json)
##### `{`
##### `   "이름" : "홍길여",`
##### `  "나이" : 25,`
##### `   "성별" : "여",`
##### `   "주소" : "충남 천안시 한국기술교육대",`
##### `   "특기" : ["배드민턴", "탁구"],`
##### `   "가족관계" : {"#":2, "아버지": "봉산" "소이":""},`
##### `   "회사" : "스토리조아"`
##### `}`

#### JSON 로드 예제
##### `<!DOCTYPE html>`
##### `<html>`
##### `<head>`
##### `<meta charset="utf-8">`
##### `<title> D3: Loading data from a json file </title>`
##### `<script src="https://d3js.org/d3.v3.min.js"></script>`
##### `</head>`
##### `<body>`
##### `<script type="text/javascript">`
##### `   d3.csv("./hong.json", function(data){`
##### `     console.log(data);`
##### `   });`
##### `</script>`
##### `</body>`
##### `</html>`

#### 3. D3.js로 SVG 다루기
##### * SVG(Scalable Vector Graphics): 2차원 벡터 그래픽을 표현하기 위한 XML 기반의 파일 형식
#####  오픈 표준의 벡터 그래픽 파일 형식

##### SVG의 특징
##### * XML로 기술
##### * 웹브라우저 상에서 열람 가능
##### * 문서 편집기 등에서 편집 가능
##### * 하이퍼링크를 이미지에 걸거나 자바스크립트 등과 연동 가능
##### * 벡터 그래픽스이므로 확대나 축소를 해도 화질에는 변화 없음
##### SVG로 원 그리기
##### `<!DOCTYPE html>`
##### `<html>`
##### `<body>`
##### `<svg height="100" width="100">`
##### `   <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red"/>`
##### `   SVG가 당신의 브라우저에서 지원하지 않습니다.`
##### `</svg>`
##### `</body>`
##### `</html>`
##### SVG로 폴리라인 그리기
##### `<!DOCTYPE html>`
##### `<html>`
##### `<body>`
##### `<svg height="200" width="500">`
##### `  <polyline points="20,20 40,25 60,40 80,120 120,140 200,180" `
##### `   style="fill:none;stroke:black;stroke-width:3" />`
##### `Sorry, your browser does not support inline SVG.`
##### `</svg>`
##### `</body>`
##### `</html>`
##### 필터 효과 주기
##### `<svg height="110" width="110">`
##### `<defs>`
##### `   <filter id="f1" x="0" y="0">`
##### `      <feGaussianBlur in="SourceGraphic" stdDeviation="15" />`
##### `   </filter>
##### `</defs>`
##### `<rect width="90" height="90" stroke="green" stroke-width="3" fill="yellow" filter="url(#f1)" />`
##### ` Sorry, your browser does not support inline SVG.`
##### `</svg>`
##### SVG 파일 불러오기 (index.html)
##### `<!DOCTYPE html>`
##### `<meta charset="utf-8">`
##### `<body>`
##### `<script src="http://d3js.org/d3.v3.min.js"></script>`
##### `<script>`
##### `d3.xml("rect01.svg", "image/svg+xml", function(error, xml){`
##### `  if (error) trhow error;`
#####       document.body.appendChild(xml.documentElement);`
##### `});`
##### `</script>`
##### 
##### rect01.svg
##### `<?xml version="1.0" standalone="no"?>`
##### `<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN"`
##### ` "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">`
##### `<svg width="600px" height="400px" viewBox="0 0 600 400"`
##### `  xmlns="http://www.w3.org/2000/svg" version="1.1">`
##### `  <desc>사각형 만들기</desc>`
##### 
##### `<!--Show outline of canvas using 'rect' element-->`
##### `<rect x="1" y="1" width="200" height="200"`
#####     fill="none" stroke="blue" stroke-width="2"/>
##### `<rect x="250" y="100" width="200" height="100"`
#####     fill="cyan" stroke="navy" stroke-width="10" />`
##### `</svg>`

##### *csv 한글 깨질 경우 저장할 때 utf-8로 저장하면 안 깨짐
