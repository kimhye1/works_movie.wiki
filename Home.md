## Works Movie
### 목차
##### 1. [프로젝트 선정](#selectedProject)
##### 2. [목표 및 예상 결과물](#purpose)
##### 3. [Feature일정 산정 및 상세 기능 명세](#schedule)
##### 4. [프로토타입 및 Flow 설계](#prototype)
##### 5. [제약 사항](#spec)
##### 6. [기술 검토](#technicalReview)
##### 7. [설계도](#structure)
##### 8. [이슈 내용 (문제점 & 해결 방법)](#problemAndSolution)
##### 9. [참고 문헌](#reference)

<br>
***
<br>

## <a name="selectedProject"></a>프로젝트 선정
_짧은 동영상을 촬영하여 파일로 아카이빙 및 재생 기능 (LINE의 스냅무비 참고)_
<br><br>

<sub>※ LINE 스냅무비<br>
LINE 스냅무비는 30초 이내로 영상을 만들고 꾸밀 수 있는 어플리케이션으로,<br>
여러 개의 동영상을 촬영 및 재생, 하나의 동영상으로 저장, 공유할 수 있으며<br>
필터, 모션 타이틀, 배경 음악으로 동영상을 다양하게 편집할 수 있는 기능을 제공한다.</sub><br>  

![스냅무비](http://i.imgur.com/vbY3AHh.png)
<br><br><br>

## <a name="purpose"></a>목표 및 예상 결과물
- 목표
  - iOS의 기본 UI 구성 방법과 오토레이아웃을 이용한 배치 방법을 공부한다.
  - 카메라와 session을 유지하며 촬영을 수행할 수 있는 기능을 개발한다.
  - 동영상 데이터를 인코딩하여 로컬에 저장 및 공유할 수 있도록 프레임워크의 api와 원리를 공부한다.

- 예상 결과물
  - LINE 스냅무비를 벤치 마킹하여 1. 짧은 동영상을 여러개 찍을 수 있는 기능 2. 녹화된 동영상들을 하나의 동영상으로 합치는 기능 3. 하나로 합친 동영상을 인코딩하여 로컬에 저장하는 기능 4. 로컬에 저장된 동영상을 공유하는 기능을 포함하는 독립적인 앱을 구현한다. 
<br><br><br>

## <a name="schedule"></a>Feature일정 산정 및 상세 기능 명세
![일정 산정 및 상세 기능 명세](http://i.imgur.com/jVjYQ8g.png)<br><br>
Feature에 따른 상세 기능 명세 
![상세기능](http://i.imgur.com/MEjdjr3.png)
링크 : https://docs.google.com/spreadsheets/d/1wURn4_IyiLLgbP86Q_dGl-AQdaVlH3d-m-1O4MJC-2w/edit?usp=sharing <br><br>
마일스톤 버전별 변경 사항 요약 
링크 : https://docs.google.com/spreadsheets/d/1wURn4_IyiLLgbP86Q_dGl-AQdaVlH3d-m-1O4MJC-2w/edit#gid=155774103
<br><br><br>

## <a name="prototype"></a>프로토타입 및 Flow 설계
![flow설계](http://i.imgur.com/nefzubE.jpg)

① Root 뷰컨트롤러에는 동영상 촬영 버튼과 내 동영상 보기 버튼이 있다. 동영상 촬영 버튼을 누르면 카메라로 촬영되는 화면이 뜬다.<br><br>
② 촬영 버튼을 누르면 버튼을 누르고 있는 시간 동안 동영상이 녹화되고 버튼에서 손을 떼면 녹화가 중지된다. 휴지통 모양 버튼을 누르면 이전 터치에서 녹화된 동영상이 리셋된다. 확인 버튼을 누르면 동영상 촬영이 완료되고, WMPlayAndStoreVideoViewController로 이동한다.<br><br>
③ 동영상 재생 버튼을 누르면 촬영한 영상이 재생된다. 백 버튼을 누르면 촬영 화면으로 다시 돌아간다. 촬영 모양 버튼을 누르면 새로운 동영상 촬영 화면으로 넘어간다. 저장 버튼을 누르면 녹화된 영상이 로컬에 저장된다.<br><br>
④ Root 뷰컨트컨트롤러에서 내 동영상 보기 버튼을 누르면 로컬에 저장돼 있는 동영상 리스트를 불러온다. 동영상 리스트 중 하나를 선택해 확인 버튼을 누르면 WMTrimVideoViewController로 이동한다.<br><br>
⑤ 여기서는 Pen 제스쳐로 동영상을 잘라낼(trim) 영역을 지정하여 잘라낼 수 있다. 취소 버튼을 누르면 전 단계인 동영상 리스트 뷰로 넘어가고, 완료 버튼을 누르면  WMPlayAndShareViewController로 이동한다.<br><br>
⑥ 재생 버튼을 누르면 편집된 동영상이 재생된다. 백버튼을 누르면 이전의 편집 화면으로 돌아간다. 공유 버튼을 누르면 동영상이 공유된다.


① Main 뷰컨트롤러에는 동영상 촬영 버튼과 동영상 가져 오기 버튼이 있다. 동영상 촬영 버튼을 누르면 동영상을 촬영할 수 있는 화면이 뜬다. 동영상 가져 오기 버튼을 누르면 로컬에 저장된 비디오의 리스트를 보여주는 화면이 뜬다.<br><br>
② record 버튼을 0.5초 이상 누르고 있으면 동영상이 녹화되고, 버튼에서 손을 떼면 녹화가 중지된다. 버튼을 터치할 때마다 새로운 동영상이 촬영돼 기존에 촬영된 영상에 이어진다. back 버튼을 누르면 촬영된 영상이 모두 리셋되고 ①로 돌아간다. 카메라 전환 버튼을 누르면 전방/후방 카메라가 전환된다. 
휴지통 모양 버튼을 누르면 이전 터치에서 녹화된 동영상이 삭제된다. 촬영된 모든 영상이 리셋될 때 까지 터치할 수 있다. 체크 버튼을 누르면 동영상 촬영이 완료되고, ③으로 이동한다.<br><br>
③ ②에서 촬영된 동영상을 재생할 수 있으며, 동영상에 원하는 필터를 적용해 플레이 할 수 있다. back 버튼을 누르면 ②에서 촬영된 동영상 데이터들을 유지한 채 ②로 돌아가 촬영된 동영상에 이어 새로운 동영상을 녹화할 수 있다. 오른쪽 상단의 reset 버튼을 누르면 ②에서 촬영된 모든 영상이 삭제되고 ②로 돌아가서 새로운 영상을 촬영할 수 있도록 한다.<br><br> 
④ 동영상 재생 버튼을 누르면 촬영한 영상이 재생된다. back 버튼을 누르면 ③화면으로 다시 돌아간다. 저장 버튼을 누르면 녹화된 동영상이 로컬에 저장되고, 공유 버튼을 누르면 녹화된 영상을 원하는 곳에 공유할 수 있다.<br><br> 
⑤ 로컬에 저장돼 있는 동영상의 리스트를 불러온다. back 버튼을 누르면 ①으로 돌아간다. 리스트 중 하나의 동영상을 선택할 수 있고 선택 완료 버튼을 누르면  ⑥으로 이동한다.<br><br>  
⑥ 동영상을 플레이 할 수 있고, back 버튼을 누르면 ⑤로 돌아가 다시 동영상을 선택할 수 있다. 녹음 버튼을 누르면 동영상이 플레이 됨과 동시에 동영상에 오디오를 녹음시킨다. 녹음 버튼을 다시 누르면 녹음이 중지된다. 취소 버튼을 누르면 최근에 녹음한 데이터가 리셋된다. 완료 버튼을 누르면 녹음이 완료되고 으로 이동한다.<br><br> 
⑦ 오디오가 입혀진 동영상을 재생할 수 있다. back 버튼을 누르면 ⑥으로 돌아간다. 저장 버튼을 눌러서 편집 완료된 영상을 카메라 롤에 저장할 수 있고, 공유 버튼을 눌러서 결과물을 원하는 곳에 공유할 수 있다.  
<br><br><br>


## <a name="spec"></a>제약 사항
- iOS 버전 제약 사항<br><br>
사용하고 있는 기술 set들이 요구하는 최소 iOS 버전은 다음과 같습니다.<br><br>
-GPU Image  - Core Image (part of iOS 5.0) <br>
-AVFoundationFramework iOS 2.2<br>
  이에 지원 최소 버전은 iOS 5.0으로 제약사항을 지정합니다.  <br>

- 단말기 제약 사항<br><br>
iPhon4S 이전의 버전은, 이번에 iOS10으로의 업데이트 단말에서 iPhon4S가 제외되었고,<br> 
화면의 비율이  현재 주로 사용되는 단말기와 현저하게 차이가 난다고 판단하여, 지원하는 하드웨어는 iPhon5, 5C, 5S, 6, 6S, 6SPuls, SE로 한정하기로 결정하였습니다.




<br><br>

## <a name="technicalReview"></a>기술 검토
- AV Foundation Framework
 - [Camera Setting And Preview [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0%5D-video-camera-setting-and-preview)
    - AVCaptureSession 
    - AVCaptureDevice   
    - AVCaptureDeviceInput
    - AVCaptureVideoPrevieLayer
    - AVCaptureMovieFileOutput
 - [Play Multiple Video [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0%5D-Play-Video)
    - AVPlayer
    - AVQueuePlayer 
 - [Getting Thumbnail From Video [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0%5D-Getting-thumbnail-from-video)
    - AVAssetImageGenerator
 - [Merge & Store Video [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0%5D-Merge-&-Store-Video)
    - AVMutableCompositionTrack
    - AVAssetExportSession

- Collection view : 아이폰의 카메라 롤 같은 Grid형식의 UI로 로컬의 동영상 리스트를 불러오기 위함 
- PHAsset : 로컬에 저장된 이미지를 불러오기 위함 
- Share Extension : 동영상 공유 기능 
<br><br><br>

## <a name="structure"></a>설계도
![설계도](http://i.imgur.com/RmUjqXV.png)
* __WMModel__

이 프로젝트에서는 동영상을 다양한 방법으로 다루게 된다. PHAsset으로 로컬의 동영상의 메타정보를 가져와 다루기도 하고, 촬영한 동영상을 AVCaptureOutput으로 다루기도 한다. 이처럼 다양한 형태의 동영상을 하나의 모델로 wrapping하여 다루기 위해 다양한 동영상 형태에 대한 프로퍼티를 가지고 있는 모델 객체를 만들었다. Model객체는 VideoModel과 AudioModel로 realization된다. 

* __WMModelManager__

동영상 데이터 모델들을 컨트롤하는 객체이다. 여러개의 동영상을 촬영하면, ModelManager가 가진 MutableArray에 그 동영상들을 하나씩 추가할 수 있도록 하고, 동영상을 삭제할 때에도 ModelManager의 삭제 메소드를 호출해 삭제하는 등, WMModelManager를 이용해서만 모델들을 컨트롤 하도록 설계했다.

* __WMShootingVideoViewController__

동영상 촬영 및 삭제 기능을 포함한다. AVFoundation Framework를 활용하여 카메라(Capture device)와 연결(Session)을 맺고 이에 대한 preview(AVCapturePreviewLayer)를 통해 카메라에서 촬영되는 것을 화면으로 보여주도록 구현한다. 또한 WMModelManager 객체를 프로퍼티로 가지고 있으면서, 촬영되는 동영상을 WMModelManager에 추가하고, 삭제 버튼을 누르면 역시 WMModelManager를 이용해 array의 lastObject메소드를 이용해 마지막에 촬영된 영상을 삭제한다.

* __WMPlayAndStoreViewController__

촬영한 동영상들을 이어 붙여 재생할 수 있도록 하고, 로컬에 최종적으로 저장하는 기능을 제공한다. 역시 AVFoundation Framework의 output객체를 이용해 AVPlayerItem을 만들어 동영상 파일을 재생할 수 있도록 한다. 또한 저장 버튼을 누르면 특정 경로에 동영상 파일을 저장하게 되는데, 동영상파일이 중복되지 않도록 날짜+UUID 형태로 동영상 이름을 지정한다.

* __WMShowVideosViewController__

내 로컬에 있는 동영상들을 Collection View를 이용해 보여주는 기능을 제공한다. 로컬에서 동영상의 썸네일 이미지를 가져오기 위해 Photo Framework를 사용한다. 또한 사용된 이미지들을 캐싱하여 성능이슈를 해결한다.

* __WMPlayAndShareViewController__

로컬의 동영상을 플레이 해 보고, 공유할 수 있는 기능을 제공한다. 해당 기능을 구현하기 위해 Share Extension을 활용한다.

* __WMVideoPlayView__

PlayAndStoreViewController와 WMPlayAndShareViewController에서 중복해서 동영상을 플레이하는 view를 이용하고 있다. 동영상을 재생하는 기능은 동영상 관련 기능에 있어 가장 많이 재사용 될 수 있는 기능 중 하나라고 판단을 하여 이 부분을 분리하여 구현하기로 설계하였다. delegate를 직접 만들어 동영상이 끝나는 등의 이벤트가 발생하면 View Controller에게 알려 줄 수 있도록 설계하였다. 
<br><br><br>


## <a name="problemAndSolution"></a>이슈 내용 (문제점 & 해결 방법)
- 컨스트레인트로 뷰의 배치를 지정하기 위해서는 view.translatesAutoresizingMaskIntoConstraints = NO; 를 해줘야하는 이유를 이해했다. super 뷰의 크기에 따라 child뷰의 크기가 auto resizing되는 방식이 iOS의 예전 기본 방식이 었는데, 오토레이아웃이 도입되면서 auto resizing을 하는 부분이 컨스트레인트로 만들어지게 된다. 따라서 auto resizing에 해당하는 컨스트레인트가 생성되지 않도록 설정을 해줘야만 내가 의도하는대로 컨스트레인트가 충돌나지 않고 설정 할 수 있다는 것을 알게되었다.

- [[UICollectionView alloc] init]을 호출한 뒤 실행하면 계속 앱이 죽는 문제가 발생. 
Collection view는 자기 자신이 가진 cell들을 grid방식으로 표현을 하는데, collection view에게 cell들간의 간격이나 cell의 크기에 관한 정보를 전혀 알려주지 않았기 때문에 발생하는 문제였다. 그래서 생성자를 확인하니 initWithFrame:layout:이라는 초기화 메소드가 있다는 것을 알게 되어, UICollectionViewFlowLayout이라는 default레이아웃을 파라미터로 전달했더니 Collection View가 화면에 잘 나왔다.

- Collection view를 화면에 표현하기 위해서는 UICollectionViewDelegate와, UICollectionViewDataSource라는 두개의 델리게이트를 반드시 구현해야한다. 왜냐면 Collection view를 생성하여 뷰컨트롤러의 root 뷰에 붙이기는 했지만, cell에 어떤 데이터가 들어갈지, cell은 몇개나 보여줘야할지에 대한 정보를 Collection View는 전혀 알지 못한다. 따라서 Collection View가 내가 몇개의 cell을 표현해야돼?라고 물으면 대답해줄 수 있는 메소드를 dataSource역할을 하는 객체에 반드시 구현되어 있어야하고, Collection View가 각 Cell에 어떤 정보를 표현해야돼? 라고 물으면 ~~한 cell을 보여줘 라고 대답해줄 수 있는 메소드가 역시 dataSource에 구현되어 있어야한다. 또한 각 cell이 선택되었을 때 어떤 처리를 할 것인지를 구현하기 위해서는 delegate 객체에 collectionView:didSelectItemAtIndexPath:메소드가 구현되어 있어야한다.

- Collection View의 Cell이 재사용 되는 메카니즘에 대한 이해. 예를 들어서 컬렉션 뷰가 1000개의 사진 이미지를 표시해야 한다고 할 때 한 번에 사용자에게 보여지게 되는 셀들은 화면의 제약 때문에 몇 개 되지 않는다. 그런데 화면에서 나타났다가 사라지는 수많은 셀들을 모두 만들어 둔다면 비효율 적일 것이다. 대신 몇 개의 셀만 생성해 놓고 적절히 셀들을 재사용 한다면 훨씬 효율적일 것이다. 따라서 collectionView:cellForRowAtIndexPath:메소드에서 cell객체를 직접 생성하는 것이 아니라, Collection view에 cell객체를 등록해놓고 Collection view가 알아서 재사용할 cell이 없으면 객체를 생성해서 건내주고, 재사용할 cell이 있으면 그 cell을 건내주도록 dequeueReusableCellWithReuseIdentifier:forIndexPath: 메소드를 이용해야하는 이유를 이해하게 되었다. 또한 Collection View에 여러가지 타입의 Cell이 들어올 수 도 있으므로 이를 구분 할 수 있도록 reuseableIdentifier를 매개변수로 전달해야한다는 점도 이해하였다.

- Collection View에 등록해둔 UICollectionViewCell객체는 initWithFrame:메소드로 초기화 된다는 점을 알게되었다.(UICollectionViewCell을 상속받은 객체에 init을 오버라이딩하여 필요한 초기화 작업을 했는데 아무런 변화가 없어 한참 시간을 보냈는데, 알고보니, UICollectionViewCell은 내가 직접 생성하지 않고 CollectionView에 등록해두면 CollectionView가 생성하게 되는데, 이때 CollectionView가 Cell을 초기화하는 메소드가 initWithFrame:여서 내가 구현한 코드가 하나도 실행이 안되는 것이었다

- 실제 이미지를 그대로 가져와 Collection view에 넣어 표시하다보니, 큰 이미지들이 동시에 표시되어야해서 화면이 버벅이다가 결국 메모리가 넘쳐 앱이 죽어버리는 현상이 발생했다. Collection View에 표시되는 이미지는 굉장히 작은데, 원본 이미지를 가져올 필요는 없다고 생각됐고, PHImageManager에서 이미지를 불러올 때, 이미지 크기를 지정하여 보내면 그 크기에 맞는 thumbnail로 UIImage를 받을 수 있다는 점을 알게 되었다.
<br><br><br>

## <a name="reference"></a>참고 문헌
- AV Foundation framework <br>
  - Custom Camera View & Taking Photos : <br> https://www.youtube.com/watch?v=Xv1FfqVy-KM  <br>
  - AVFoundation Programming Guide : https://developer.apple.com/library/ios/documentation/AudioVideo/Conceptual/AVFoundationPG/Articles/00_Introduction.html#//apple_ref/doc/uid/TP40010188-CH1-SW3 <br>
  - AVFoundation Programming Guide 번역 자료 : <br> http://mygeni.tistory.com/116 <br>
  - AVFoundation Programming Guide 번역 자료 : <br> http://blog.naver.com/PostView.nhn?blogId=woohmh&logNo=30187707540&parentCategoryNo=&categoryNo=54&viewDate=&isShowPopularPosts=false&from=postView
 <br>
  - AVCaptureSession 참고 도서 : <br> https://books.google.co.kr/books?id=2sajAgAAQBAJ&pg=PT425&lpg=PT425&dq=AVCaptureSession&source=bl&ots=PcKCc5WLxe&sig=KEv9xGp-eE16TC4fzZGH4E45iZk&hl=ko&sa=X&ved=0ahUKEwj538PJtM_NAhVJGJQKHYQVDpoQ6AEIUzAJ#v=onepage&q=AVCaptureSession&f=false <br>
  - custom video camera with AVFoundation : <br> https://www.invasivecode.com/weblog/a-very-cool-custom-video-camera-with/?doing_wp_cron=1468052640.3433840274810791015625 <br>
  - real time video processing on iOS with AVFoundation : <br> https://www.invasivecode.com/weblog/a-quasi-real-time-video-processing-on-ios-in/ <br>
  - capturing video on iOS : <br> https://www.objc.io/issues/23-video/capturing-video/ <br>
  - Record Video With AVCaptureSession : <br> http://www.ios-developer.net/iphone-ipad-programmer/development/camera/record-video-with-avcapturesession-2 <br>
  - Merging Audio and Video in Native iOS : <br> http://developer.telerik.com/featured/merging-audio-video-native-ios/ <br>
  - Merge multiple videos in objective-c : <br> https://iosdevelopercloud.wordpress.com/2014/09/14/merge-multiple-videos-in-objective-c/ <br>
  - Setting the orientation of video with AV Foundation : <br> https://developer.apple.com/library/ios/qa/qa1744/_index.html#top <br>
  - Capturing videos on the iPhone and rotating them based on orientation : <br>  http://runkalrun.blogspot.kr/2013/01/capturing-videos-on-iphone-and-rotating.html <br><br>


- Collection view <br>
  - Collection view Programming Guide for iOS : <br> https://developer.apple.com/library/prerelease/content/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40012334-CH1-SW1 <br>
  - getting images from local device sample code : <br> 
https://developer.apple.com/library/ios/samplecode/UsingPhotosFramework/Listings/SamplePhotosApp_AAPLRootListViewController_m.html <br>

- App life cycle <br>
  - http://rhammer.tistory.com/94
 
- star uml 사용법 참고  <br>
  - http://www.nextree.co.kr/p6753/
  - https://developer.apple.com/library/prerelease/content/documentation/General/Conceptual/DevPedia-CocoaCore/MVC.html#//apple_ref/doc/uid/TP40008195-CH32-SW1

- icon image sorce <br>
  - https://www.google.co.kr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&sqi=2&ved=0ahUKEwiGzdzj_ODNAhXFFZQKHRmsDpcQFgglMAA&url=https%3A%2F%2Ficons8.com%2Ffree-ios-7-icons-in-vector%2F&usg=AFQjCNGOmhU100BDAuuK3NJAv97lvt5Lhw&sig2=xDI_2GZUraBzw0TS87UFSQ

- make circular button <br>
  - http://stackoverflow.com/questions/6952755/how-to-create-a-round-button

- CMTime 
  -  http://developer.apple.com/library/ios/#DOCUMENTATION/AudioVideo/Conceptual/AVFoundationPG/Articles/05_MediaRepresentations.html

- DACircularProgress
  - https://github.com/danielamitay/DACircularProgress