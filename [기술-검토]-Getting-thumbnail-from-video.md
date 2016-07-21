# getting thumbnail from video 
Asset으로부터 썸네일을 추출하려고 하면 AVAssetImageGenerator를 활용하면 된다.<br>
```
AVAssetImageGenerator* imageGenerator = [AVAssetImageGenerator assetImageGeneratorWithAsset:Asset];
```
<br>
특정 시점의 이미지를 추출하려면  copyCGImageAtTime:actualTime:error: 를 사용한다. <br>
첫 번째 파라미터로 이미지 생성을 원하는 시간을 넘기고, 두 번째 파라미터로 CMTime 포인터를 넘긴다.<br>
```
[imageGenerator copyCGImageAtTime:CMTimeMake(0, 0) actualTime:&actualTime error:&error]];
```

