1. Contents extractor from web page (웹페이지 본문 추출)
 * 목적
    * Index시 본문영역만을 적용하여 페이지 내용 추출의 정확도 향상
    * Customized UI 구성을 위한 meta 기반 contents의 추출
 * 방식
    * 동일값을 가지는 TextNode는 Duplicated 처리(제거)
    * TBD

 * URL에 패턴식(정규식 변형) 추출 : 향후 유사 Template Page 추출에 활용
 (ex.1)http://news.chosun.com/site/data/html_dir/2015/12/27/2015122700214.html
    -->http://news.chosun.com/site/data/html_dir/%d[4]/%d[2]/%d[2]/%d[+].html
 (ex.2)http://news.naver.com/main/read.nhn?oid=018&sid1=101&aid=0003435915&mid=shm&cid=428288&mode=LSD&nh=20151227114901
    -->http://news.naver.com/main/read.nhn?oid=%d[3]&sid1=%d[3]&aid=%d[10]&mid=%s[3]&cid=%d[6]&mode=%s[2]&nh=%d[+]

 * DOM Node 패턴식 추출 : 향후 Document내에 유사 군집 Context 추출에 활용
    * 추출 규칙 : Node Index, Template Node stone, Element Path and etc
    * 페이지내에서 공통적으로 등장하는 Element 및 TextNode를 offset stone으로 활용

2. Viewer based on D3
3. Analyzer based on MR
4. Crawler base on Distributed mode
5. Inverse Linker