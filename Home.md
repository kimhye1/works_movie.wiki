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
![일정 산정 및 상세 기능 명세](http://i.imgur.com/u7cJWay.png)
![명세2](http://i.imgur.com/T4PklQd.png)<br><br>
Feature에 따른 상세 기능 명세 
![상세기능](http://i.imgur.com/4PdhMIQ.png)
![상세기능2](http://i.imgur.com/TnfNzJa.png)
링크 : https://docs.google.com/spreadsheets/d/1wURn4_IyiLLgbP86Q_dGl-AQdaVlH3d-m-1O4MJC-2w/edit?usp=sharing <br><br>
마일스톤 버전별 변경 사항 요약 
링크 : https://docs.google.com/spreadsheets/d/1wURn4_IyiLLgbP86Q_dGl-AQdaVlH3d-m-1O4MJC-2w/edit#gid=155774103
<br><br><br>

## <a name="prototype"></a>프로토타입 및 Flow 설계
![flow설계](http://i.imgur.com/s6r0mB7.jpg)

① 
- Main 뷰컨트롤러에는 **동영상 촬영 버튼**과 **동영상 가져 오기 버튼**이 있다. 
- 동영상 촬영 버튼을 누르면 동영상을 촬영할 수 있는 화면(②)이 뜬다. 
- 동영상 가져 오기 버튼을 누르면 로컬에 저장된 비디오의 리스트를 보여주는 화면(⑤)이 뜬다.<br><br>

② 
- **record 버튼을 0.5초 이상 누르고 있으면** 동영상이 **녹화**되고, 버튼에서 **손을 떼면** 녹화가 **중지**된다. 버튼을 터치할 때마다 새로운 동영상이 촬영돼 기존에 촬영된 영상에 이어진다. 
- **back 버튼**을 누르면 촬영된 영상이 모두 **리셋**되고 ①로 돌아간다.
- **카메라 전환 버튼**을 누르면 **전방/후방 카메라가 전환**된다. 
- **휴지통 모양 버**튼을 누르면 **이전 터치에서 녹화된 동영상이 삭제**된다. 촬영된 모든 영상이 리셋될 때 까지 터치할 수 있다. 
- **체크 버튼**을 누르면 동영상 **촬영이 완료**되고, ③으로 이동한다.<br><br>

③ 
- ②에서 촬영된 동영상을 **재생**할 수 있으며, 동영상에 원하는 **필터를 적용**해 플레이 할 수 있다. 
- **back 버튼**을 누르면 ②에서 촬영된 동영상 **데이터들을 유지한 채 ②로 돌아가** 촬영된 동영상에 이어 새로운 동영상을 녹화할 수 있다. 
- 오른쪽 상단의 **reset 버튼**을 누르면 ②에서 촬영된 **모든 영상이 삭제되고 ②로 돌아가서** 새로운 영상을 촬영할 수 있도록 한다.<br><br> 

④ 
- 동영상 **재생 버튼**을 누르면 촬영한 영상이 **재생**된다. 
- **back 버튼**을 누르면 ③화면으로 다시 **돌아간다**. 
- 저장 버튼을 누르면 녹화된 동영상이 로컬에 **저장**되고, 
- 공유 버튼을 누르면 녹화된 영상을 원하는 곳에 **공유**할 수 있다.<br><br> 

⑤ 
- 로컬에 저장돼 있는 **동영상의 리스트를 불러온다**. 
- back 버튼을 누르면 ①으로 돌아간다. 
- 리스트 중 하나의 동영상을 선택할 수 있고 선택 완료 버튼을 누르면 ⑥으로 이동한다.<br><br>  

⑥ 
- 동영상을 플레이 할 수 있다. 
- back 버튼을 누르면 ⑤로 돌아가 다시 동영상을 선택할 수 있다. 
- **녹음 버튼**을 누르면 동영상이 플레이 됨과 동시에 동영상에 오디오를 **녹음**시킨다. 녹음 버튼을 다시 누르면 녹음이 중지된다. 
- **취소 버튼**을 누르면 **최근에 녹음한 데이터가 리셋**된다. 
- **완료 버튼**을 누르면 녹음이 **완료**되고 으로 이동한다.<br><br>
 
⑦ 
- **오디오가 입혀진 동영상을 재생**할 수 있다. 
- back 버튼을 누르면 ⑥으로 돌아간다. 
- 저장 버튼을 눌러서 편집 완료된 영상을 카메라 롤에 **저장**할 수 있고, 
- 공유 버튼을 눌러서 결과물을 원하는 곳에 **공유**할 수 있다.  
<br><br><br>


## <a name="spec"></a>제약 사항
- iOS 버전 제약 사항<br><br>
**최소 버전은 iOS 8.0으로 제약사항을 지정합니다.  **<br><br>
사용하고 있는 기술 set들이 요구하는 최소 iOS 버전은 다음과 같습니다.<br>
-GPU Image  - Core Image (part of iOS 5.0) <br>
-AVFoundationFramework iOS 2.2+<br>
  -UIAlertController iOS 8.0+<br>
-PHImageManager iOS 8.0+<br>
-PHCachingImageManager iOS 8.0+<br>

- 단말기 제약 사항<br><br>
**iPhon5, 5C, 5S, 6, 6S, 6SPuls, SE로 한정합니다.**<br><br>
iPhon4S 이전의 버전은, 이번에 iOS10으로의 업데이트 단말에서 iPhon4S가 제외되었고,<br> 
화면의 비율이  현재 주로 사용되는 단말기와 현저하게 차이가 난다고 판단하였습니다.




<br><br>

## <a name="technicalReview"></a>기술 검토
- AV Foundation Framework
 - [Camera Setting And Preview [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0%5D-video-camera-setting-and-preview)
    - AVCaptureSession 
    - AVCaptureDevice   
    - AVCaptureDeviceInput
    - AVCaptureVideoPrevieLayer
    - AVCaptureMovieFileOutput
 - Record Video
 - [Play Single/Multiple Video [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0%5D-Play-Video)
    - AVPlayer
    - AVQueuePlayer 
 - [Getting Thumbnail From Video [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0%5D-Getting-thumbnail-from-video)
    - AVAssetImageGenerator
 - [Merge & Store Video [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EA%B8%B0%EC%88%A0-%EA%B2%80%ED%86%A0%5D-Merge-&-Store-Video)
    - AVMutableCompositionTrack
    - AVAssetExportSession
 - Record Audio 
 - Play Audio

- Collection view : 아이폰의 카메라 롤 같은 Grid형식의 UI로 로컬의 동영상 리스트를 불러오기 위함 
- PHAsset : 로컬에 저장된 이미지를 불러오기 위함 
- Share Extension : 동영상 공유 기능 
<br><br><br>

## <a name="structure"></a>설계도
새로운 설계도로 변경 예정 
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
- [AutoLayout과 AutoResizingMask에 관한 이해 [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EC%9D%B4%EC%8A%88-%EB%82%B4%EC%9A%A9%5D-AutoLayout%EA%B3%BC-AutoResizingMask)
- [Collection View를 이용해 로컬의 이미지들을 불러올 때, 메모리 관리를 위한 이미지 캐싱에 관한 이슈 [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EC%9D%B4%EC%8A%88-%EB%82%B4%EC%9A%A9%5D-Collection-View-Cell%EC%9D%98-%EC%9E%AC%EC%82%AC%EC%9A%A9)
- [Collection View의 Cell이 재사용 되는 메커니즘에 대한 이해. [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EC%9D%B4%EC%8A%88-%EB%82%B4%EC%9A%A9%5D-Collection-View-Cell%EC%9D%98-%EC%9E%AC%EC%82%AC%EC%9A%A9
)
- [Collection View에서 Cell을 재활용함에 따라 선택되지 않은 Cell이 선택된 것 처럼 표시되게 된 이슈 [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EC%9D%B4%EC%8A%88-%EB%82%B4%EC%9A%A9%5D-Collection-View-Cell-%EC%9E%AC%ED%99%9C%EC%9A%A9-%EC%9D%B4%EC%8A%88)
- [전/후방 카메라 전환시 발생한 이슈 [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EC%9D%B4%EC%8A%88-%EB%82%B4%EC%9A%A9%5D-%EC%A0%84-%ED%9B%84%EB%B0%A9-%EC%B9%B4%EB%A9%94%EB%9D%BC-%EC%A0%84%ED%99%98%EC%8B%9C-%EB%B0%9C%EC%83%9D%ED%95%9C-%EC%9D%B4%EC%8A%88
)
- [카메라로 동영상 촬영시 Orientation이 자동으로 가로로 설정되어 이를 변경하는 이슈 [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EC%9D%B4%EC%8A%88-%EB%82%B4%EC%9A%A9%5D-%EB%B9%84%EB%94%94%EC%98%A4-orientation)
- [viewDidLoad/viewWillAppear에 관한 이슈 [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EC%9D%B4%EC%8A%88-%EB%82%B4%EC%9A%A9%5D-viewDidLoad-viewWillAppear%EC%97%90-%EA%B4%80%ED%95%9C-%EC%9D%B4%EC%8A%88)
- [Main쓰레드에서 View를 업데이트하여야 하는데, 이를 이해하지 못해 발생한 이슈 [링크] ](https://github.com/kimhye1/works_movie/wiki/%5B%EC%9D%B4%EC%8A%88-%EB%82%B4%EC%9A%A9%5D-Main%EC%93%B0%EB%A0%88%EB%93%9C%EC%97%90%EC%84%9C%EC%9D%98-View-%EC%B2%98%EB%A6%AC)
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
  - Capturing videos on the iPhone and rotating them based on orientation : <br>  http://runkalrun.blogspot.kr/2013/01/capturing-videos-on-iphone-and-rotating.html <br>
  - Capturing videos on the iPhone and rotating them based on orientation : <br>
http://runkalrun.blogspot.kr/2013/01/capturing-videos-on-iphone-and-rotating.html <br>
  - Setting the orientation of video with AV Foundation : <br>
https://developer.apple.com/library/ios/qa/qa1744/_index.html#top <br>
  - record and play audio using avfoundation framework : <br>
http://www.appcoda.com/ios-avfoundation-framework-tutorial/ <br><br>


- Collection view <br>
  - Collection view Programming Guide for iOS : <br> https://developer.apple.com/library/prerelease/content/documentation/WindowsViews/Conceptual/CollectionViewPGforIOS/Introduction/Introduction.html#//apple_ref/doc/uid/TP40012334-CH1-SW1 <br>
  - getting images from local device sample code : <br> 
https://developer.apple.com/library/ios/samplecode/UsingPhotosFramework/Listings/SamplePhotosApp_AAPLRootListViewController_m.html <br><br>


- Photos Framework <br>
  - PHImageManager API Reference : <br>
https://developer.apple.com/reference/photos/phimagemanager?language=objc <br>
  - PHCachingImageManager API Refrence : <br>
https://developer.apple.com/reference/photos/phcachingimagemanager?language=objc <br><br>

- Extension <br>
  - App Extension - iOS Developer Library : <br>
https://developer.apple.com/library/ios/documentation/General/Conceptual/ExtensibilityPG/ <br>
  - Share extension : <br>
https://developer.apple.com/library/ios/documentation/General/Conceptual/ExtensibilityPG/Share.html#//apple_ref/doc/uid/TP40014214-CH12-SW1 <br>
  - MacOS 10.10 & iOS 8 새기능 익스텐션(Extensions) 개념 잡기 : <br>
http://www.letmecompile.com/extensions-for-macos-10-10-ios-8/ <br>
  - Share Extension, UIActivityViewController, and UX Concerns in iOS 8 : <br>
http://getnotebox.com/developer/uiactivityviewcontroller-ios-8/<br>
  - Share Extension in iOS 8 : <br>
http://www.theappguruz.com/blog/share-extension-in-ios-8 <br> 
  - UIActivityViewController Class Reference : <br>
https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIActivityViewController_Class/ <br><br>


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