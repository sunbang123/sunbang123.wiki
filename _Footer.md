서비스 산업 종사자를

위한 빅데이터 분석

서울시남부기술교육원 채명호, 양지은, 김선영

채명호 김선영 양지은

팀원

연구 배경 및 목적

분석과정

분석결과

기대효과
목차

서비스 산업 종사자의 어려운 업무 현실
코로나가 삶의 일부가 되어버린 포스트 코로나 시대
정부 주도의 노동 시간 연장의 목소리가 높아지고 있습니다.
이처럼 개선되지 않고 지속적으로 문제가 드러나는 산업현장 종사자의 어려움을 공감하고
개선에 도움이 되고자 연구를 하게되었습니다.

근로자의 안전과 보건 문제 해결

연구배경 및 목적

서비스 산업 종사자의 어려움

영화<다음 소희>

2023년 2월 8일 개봉.
2017년 전주에서 일어난 콜센터 현장실습생 사건
을 모티브로 한 영화.
<다음 소희>는 당찬 열 여덟 고등학생 ‘소희’가
현장 실습에 나가면서 어려움을 겪게 되고 그로 인
해 스스로 목숨을 끊습니다.
이를 조사하던 형사 ‘유진’이 마주하게 우리사회의
어둔운 현실을 그린 이야기입니다.

근무시간 가중

정부는 지난 6일 70년간 유지된 '1주 단위' 근로시간 제도 개편안을 발표했다. '주 52시간'(기본 40시간+연장근로 최대
12시간) 틀을 유지하되 노사 합의로 '주' 단위가 아니라 '월·분기·반기·연' 단위로 근로시간을 운영할 수 있게 하겠다는
것이다. 개편안에 따르면 분기 단위부터는 총근로시간이 이전보다 70~90% 줄어든다. 하지만 주 단위로 봤을 때 산술적
으로 최대 69시간 근로가 가능해진다. 정부는 노동자들이 상황에 맞춰 노동시간을 탄력적으로 운용할 수 있을 거라고 기
대하고 있지만, 노동계에선 '몰아서 일할 수는 있겠지만 몰아서 쉴 수는 없을 것'이라는 우려가 나오고 있다.

파일명: service.xlsx
(1)
엑셀 데이터
입력 방법

코드 입력

setwd("

c:/Rdata
")

getwd()
install.packages("

readxl") # readxl 패키지 설치

library(readxl) # readxl 패키지 로드
install.packages("

readxl") # readxl 패키지 설치

library(readxl) # readxl 패키지 로드
data <- read_excel("

service.xlsx

") # 데이터 불러오기

head(data) # 회귀모델 적합
model <- lm(ID ~ Q19_3_1 + Q19_3_2 + Q19_3_3, data = data)
summary(model) # 모델 요약

분석 방법

(1) 로지스틱 회귀분석 (2) 텍스트 마이닝
TEXT text
TexttExt
text TexT

(1)
로지스틱
회귀분석

심각도/관리 노력 정도

규모
전혀 심각하지 않음 / 별로 심각하지 않음 / 보통임 / 약간 심각함 / 매우 심각함

setwd("

c:/Rdata
")

getwd()
install.packages("

readxl") # readxl 패키지 설치

library(readxl) # readxl 패키지 로드
install.packages("

readxl") # readxl 패키지 설치

library(readxl) # readxl 패키지 로드
data <- read_excel("

service.xlsx

") # 데이터 불러오기

head(data)
# pairs 함수를 사용하여 상관분석을 수행합니다.
pairs(data[,77:80], # 분석할 변수들을 지정합니다. 여기서는 77번부터 80번 열까지의 변수를 사용합니다.
diag.panel = NULL, # 대각선에 표시할 그래프를 지정합니다. NULL로 설정하면 히스토그램이 표시됩니다.
upper.panel = NULL, # 상단에 표시할 그래프를 지정합니다. NULL로 설정하면 산점도가 표시됩니다.
lower.panel = panel.smooth) # 하단에 표시할 그래프를 지정. panel.smooth 함수를 사용하여 스무딩된 선을 그린다.
코드 아이디어

로지스틱 회귀분석
첫번째 결과 화면

Q16_1: 심각도
_6: 직장 내 신체적 폭력
_7: 직장 낸 성폭력/성희롱

Q16_2:관리노력정도
_1: 고객대상 감정노동
_2: 장시간 노동

setwd("

c:/Rdata
")

getwd()
install.packages("

readxl")

library(readxl)
install.packages("

readxl")

library(readxl)
data <- read_excel("

service.xlsx
")

head(data)

pairs(data[,77:80], # 분석할 변수들을 지정합니다. 여기서는 77번부터 80번 열까지의 변수를 사용합니다.
diag.panel = NULL, # 대각선에 표시할 그래프를 지정합니다. NULL로 설정하면 히스토그램이 표시됩니다.
upper.panel = NULL, # 상단에 표시할 그래프를 지정합니다. NULL로 설정하면 산점도가 표시됩니다.
lower.panel = panel.smooth) # 하단에 표시할 그래프를 지정. panel.smooth 함수를 사용하여 스무딩된 선을 그린다.
코드 아이디어

로지스틱 회귀분석
두번째 결과 화면

var1 = Q16_1_1
var2 = Q16_1_3
var3 = Q16_2_1
var4 = Q16_2_3

Q16_1: 심각도
_1: 고객대상 감정노동
_3: 시간 압박

Q16_2:관리노력정도
_1: 고객대상 감정노동
_3: 시간 압박

Text Mining

코드 아이디어

setwd("

c:/Rdata
")

getwd()
##Text Mining?
library(KoNLP)
install.packages("

wordcloud")

library(wordcloud)
install.packages("

wordcloud2")

library(wordcloud2)
display.brewer.all()
txt=readLines("

mining.txt"

,encoding=

"UTF-8")
nouns=sapply(txt,extractNoun,USE.NAMES=F)
class=(nouns)
nouns=unlist(nouns)
class(nouns)
nouns=Filter(function(x){nchar(x)>=2},nouns)

nouns=gsub("필요"
,
""
,nouns)

word=table(nouns)
kk=head(sort(word,decreasing = T),20)
tt=barplot(kk,col=rainbow(20),ylim = c(0,30),las=2)
text(tt,kk,label=paste0(kk,

"개"),pos=3,col=2,cex = 1.5)

frame()
set.seed(1234)
rnorm(3)
palate=brewer.pal(9,

"Set1")
wordcloud2(data=word,

size=0.6,
shape =

'diamond')

근로자의 직업만족도 개선 산업재해 예방
행복지수 향상 산업재해 건수 감소

기대효과

연구보고서 감정노동 근로자의 감정노동 실태, 위험요인, 건강영향 연구 (2021),
안전보건공단 산업안전보건연구원, p 258.

산업안전보건 실태조사 보고서 제 10차(2021), 안전보건공단 산업안전보건연구원, p 278.
참고문헌

감사합니다
THANK YOU