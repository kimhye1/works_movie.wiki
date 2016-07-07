## Works Movie
### 목차
##### 1. [프로젝트 선정](#selectedProject)
##### 2. [목표 및 예상 결과물](#purpose)
##### 3. [Feature일정 산정 및 상세 기능 명세](#schedule)
##### 4. [프로토타입 및 Flow 설계](#prototype)
##### 5. [기술 검토](#technicalReview)
##### 6. [설계도](#structure)
##### 7. [이슈 내용 (문제점 & 해결 방법)](#problemAndSolution)
##### 8. [참고 문헌](#reference)

<br>
***
<br>

## <a name="selectedProject"></a>프로젝트 선정
_짧은 동영상을 촬영하여 파일로 아카이빙 및 재생 기능 (라인의 스냅무비 참고)_
<br><br>

## <a name="purpose"></a>목표 및 예상 결과물
- 목표
  - iOS의 기본 UI 구성 방법과 오토레이아웃을 이용한 배치 방법을 공부한다.
  - 카메라와 session을 유지하며 촬영을 수행할 수 있는 기능을 개발한다.
  - 동영상 데이터를 인코딩하여 로컬에 저장 및 공유할 수 있도록 프레임워크의 api와 원리를 공부한다.

- 예상 결과물
  - LINE 스냅무비를 벤치 마킹하여 1. 짧은 동영상을 여러개 찍을 수 있는 기능 2. 녹화된 동영상들을 하나의 동영상으로 합치는 기능 3. 하나로 합친 동영상을 인코딩하여 로컬에 저장하는 기능 4. 로컬에 저장된 동영상을 공유하는 기능을 포함하는 독립적인 앱을 구현한다. 
<br><br>

## <a name="schedule"></a>Feature일정 산정 및 상세 기능 명세
![일정 산정 및 상세 기능 명세](http://i.imgur.com/AqeUPKD.png)
링크 : https://docs.google.com/spreadsheets/d/1wURn4_IyiLLgbP86Q_dGl-AQdaVlH3d-m-1O4MJC-2w/edit?usp=sharing
<br><br>

## <a name="prototype"></a>프로토타입 및 Flow 설계
![flow설계](http://i.imgur.com/qaji1pp.jpg)

① Root 뷰컨트롤러에는 동영상 촬영 버튼과 내 동영상 보기 버튼이 있다. 동영상 촬영 버튼을 누르면 카메라로 촬영되는 화면이 뜬다.<br><br>
② 촬영 버튼을 누르면 버튼을 누르고 있는 시간 동안 동영상이 녹화되고 버튼에서 손을 떼면 녹화가 중지된다. 휴지통 모양 버튼을 누르면 이전 터치에서 녹화된 동영상이 리셋된다. 확인 버튼을 누르면 동영상 촬영이 완료되고, WMPlayAndStoreVideoViewController로 이동한다.<br><br>
③ 동영상 재생 버튼을 누르면 촬영한 영상이 재생된다. 백 버튼을 누르면 촬영 화면으로 다시 돌아간다. 촬영 모양 버튼을 누르면 새로운 동영상 촬영 화면으로 넘어간다. 저장 버튼을 누르면 녹화된 영상이 로컬에 저장된다.<br><br>
④ Root 뷰컨트컨트롤러에서 내 동영상 보기 버튼을 누르면 로컬에 저장돼 있는 동영상 리스트를 불러온다. 동영상 리스트 중 하나를 선택해 확인 버튼을 누르면 WMTrimVideoViewController로 이동한다.<br><br>
⑤ 여기서는 Pen 제스쳐로 동영상을 잘라낼(trim) 영역을 지정하여 잘라낼 수 있다. 취소 버튼을 누르면 전 단계인 동영상 리스트 뷰로 넘어가고, 완료 버튼을 누르면  WMPlayAndShareViewController로 이동한다.<br><br>
⑥ 재생 버튼을 누르면 편집된 동영상이 재생된다. 백버튼을 누르면 이전의 편집 화면으로 돌아간다. 공유 버튼을 누르면 동영상이 공유된다.<br><br>

## <a name="technicalReview"></a>기술 검토
- 아이폰의 카메라 롤 같은 Grid형식의 UI로 동영상 리스트를 불러오기 위해 Collection view 사용 
- 카메라 촬영 화면을 앱에 노출시키기 위해 AV파운데이션 프레임워크 이용
- 로컬에 저장된 이미지를 불러오기 위해 PHAsset 사용 

## <a name="structure"></a>설계도

## <a name="problemAndSolution"></a>이슈 내용 (문제점 & 해결 방법)

## <a name="reference"></a>참고 문헌