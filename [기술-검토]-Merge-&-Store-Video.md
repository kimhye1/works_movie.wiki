## Merge Video
AVFoundation은 기존의 미디어 조각(일반적으로 하나이상의 비디오, 오디오 Track들)으로 새로운 asset을 생성하기위해 compositions을 사용한다. <br>
동영상 데이터는 video track과 sound track으로 나눠지는데, merge를 할 때는 각각을 따로 떼어서 병합한 후 다시 인코딩 하는 작업이 필요하다. <br>

```
self.composition = [[AVMutableComposition alloc] init];
    AVMutableCompositionTrack *compositionVideoTrack = [self.composition addMutableTrackWithMediaType:AVMediaTypeVideo preferredTrackID:kCMPersistentTrackID_Invalid]; 
    
    AVMutableCompositionTrack *soundtrackTrack = [self.composition addMutableTrackWithMediaType:AVMediaTypeAudio preferredTrackID:kCMPersistentTrackID_Invalid];
```

insertTimeRange 메소드를 이용해 time duration 만큼 해당 비디오를 insert 해준다. <bt>
```
[compositionVideoTrack insertTimeRange:CMTimeRangeMake(kCMTimeZero, videoAsset.duration) ofTrack:[[videoAsset tracksWithMediaType:AVMediaTypeVideo] objectAtIndex:0] atTime:insertTime error:nil];
[soundtrackTrack insertTimeRange:CMTimeRangeMake(kCMTimeZero, videoAsset.duration) ofTrack:[[videoAsset tracksWithMediaType:AVMediaTypeAudio] objectAtIndex:0] atTime:insertTime error:nil];
```


## Store Video To Camera Roll
AVAssetExportSession을 사용해 동영상 데이터를 export 할 수 있다. <br>
export하기 위해서는 AVAssetExportSession 객체에 output path를 지정해 주고, 인코딩을 할 파일 타입 등을 설정한다. <br>
 
```
AVAssetExportSession *exporter = [[AVAssetExportSession alloc] initWithAsset:self.composition presetName:AVAssetExportPresetHighestQuality];
    
exporter.outputURL=outputVideoURL;
exporter.outputFileType = AVFileTypeQuickTimeMovie;
exporter.shouldOptimizeForNetworkUse = YES;
```  

exportAsynchronouslyWithCompletionHandler 메소드를 이용해 export의 성공 여부에 따른 각각의 처리를 진행하게 된다. <br> 
성공했을 때는 해당 비디오 output path에 있는 동영상을 카메라 롤에 저장하도록 처리한다. <br>

```
[exporter exportAsynchronouslyWithCompletionHandler:^{
        NSLog (@"created exporter. supportedFileTypes: %@", exporter.supportedFileTypes);
        switch ([exporter status]) {
            case AVAssetExportSessionStatusFailed:
                NSLog(@"Export failed: %@", [[exporter error] localizedDescription]);
                break;
            case AVAssetExportSessionStatusCancelled:
                NSLog(@"Export canceled");
                break;
            case AVAssetExportSessionStatusCompleted:
                UISaveVideoAtPathToSavedPhotosAlbum(outputVideoPath, self, @selector(video:didFinishSavingWithError:contextInfo:), nil); 
                break;
            default :
                break;
        }
    }];
```
