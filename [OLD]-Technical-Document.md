0. User Profiling (사용자 관심사 수집)
 * 개요
    * 서비스상 제공되는 모든 사용자의 Action(클릭, 저장, 페이지 점유시간 등)을 기록하여 사용자 관심사의 Modeling
    * 모델링된 데이터를 기반으로 Contents 추천
 * 방식 (원칙)
    * 사용자의 클릭이 발생한 Anchor Text에 최상위 우선순위 부여
    * Anchor Text와 해당 Linked Page의 본문의 연관 분석 : 단어와 단어간 복수 발생시의 관심 수치(Link Weight 값 추출 필요)
    * 기본적으로 Hadoop Map-Reduce BatchJob으로 처리

1. Contents extractor from web page (웹페이지 본문 추출)
 * 목적
    * Index시 본문영역만을 적용하여 페이지 내용 추출의 정확도 향상
    * Customized UI 구성을 위한 meta 기반 contents의 추출
 * 방식
    * 동일 URL pattern의 페이지를 비교 : 중복 제거 및 Page Template 추출
    * 동일값을 가지는 TextNode는 Duplicated 처리(제거)
    * 비링크 군집 추출후 최근접 고정 TextNode or Element 추출 (인접 Node에 대한 Group화)
    * Page Template 추출 (meta, 제목, 본문 등 추출)
 * 데이터 처리 Flow
   ![CrawlFlow.jpg](https://github.com/jeff1865/xresearch4webshow/blob/master/imageInWiki/CrawlFlow.jpg)
 * 기술정리) 변동 가능한 Node 제거
    * 대상 Node는 Unlinked TextNode
    * 중복 확인을 위한 Hbase 테이블 Key 디자인 
       * 결정요소 : site_id, url, url_pattern, node_path, node_path_pattern, data and etc
       * Table Key : [url_pattern]|[node_path]|[text_value]
       * Template 추출요소 : node_path_pattern, nearest_node_stone, ex_node
 
 * 기술정리) URL에 패턴식(정규식 변형) 추출 : 향후 유사 Template Page 추출에 활용

 (ex.1)http://news.chosun.com/site/data/html_dir/2015/12/27/2015122700214.html
    -->http://news.chosun.com/site/data/html_dir/%d[4]/%d[2]/%d[2]/%d[+].html
 (ex.2)http://news.naver.com/main/read.nhn?oid=018&sid1=101&aid=0003435915&mid=shm&cid=428288&mode=LSD&nh=20151227114901
    -->http://news.naver.com/main/read.nhn?oid=%d[3]&sid1=%d[3]&aid=%d[10]&mid=%s[3]&cid=%d[6]&mode=%s[2]&nh=%d[+]'

 * DOM Node 패턴식 추출 : 향후 Document내에 유사 군집 Context 추출에 활용
    * 추출 규칙 : Node Index, Template Node stone, Element Path and etc
    * 페이지내에서 공통적으로 등장하는 Element 및 TextNode를 offset stone으로 활용

2. Viewer based on D3
 * Use Case Flow #1 : 개인화 뉴스 추천
    1. Seed URL
    2. 신규 Anchor Text
    3. URL(related Anchor Text) meta summary
    4. Show News (with News Recommendation)
    5. User Click
    6. Update & Revise User Profile

 * Use Case Flow #2 : News Show
    1. Seed URL
    2. 신규 Anchor Text
    3. URL(related Anchor Text) meta summary
    4. Show News (mode2 : Weighted Words and Images)
 
 * 주요 기술 분석
    * 한글 형태소 분석을 통한 단어 추출 및 단어간 weight 추출
    * 문서 축약, 주제 문장 추출
 
3. Analyzer based on MR
4. Crawler base on Distributed mode
5. Inverse Linker