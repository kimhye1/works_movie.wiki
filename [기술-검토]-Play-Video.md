# Playing Assets
Asset의 재생을 제어하기 위해 Player 객체를 사용하게 된다. <br>
재생을 하는동안 asset의 출력 상태를 관리하기 위해 AVPlayerItem 객체를 사용한다. <br>
1개의 Asset을 재생하기 위해서는 1개의 AVPlayer 객체를 사용한다. <br>
여러 개의 Asset들을 순차적으로 재생하기 위해서는 AVQueuePlayer를 사용한다. <br> 

# Playing Item 
```
NSURL *url = [NSURL URLWithString:@"<#Live stream URL#>];
self.playerItem = [AVPlayerItem playerItemWithURL:url];
self.player = [AVPlayer playerWithPlayerItem:playerItem];
```
<br>
play함수를 사용해 player를 재생한다. <br><br>
```[self.player play]```

# Playing Multiple Items
촬영된 다수의 동영상들을 순차적으로 재생하기 위해서 AVPlayer의 subclass인 AVQueuePlayer를 사용한다. <br>
AVQueuePlayer는 AVPlayer의 subclass로, 이 객체는 플레이어 아이템 배열로 초기화한다. <br>
```
NSArray *items = <#An array of player items#>;
AVQueuePlayer *queuePlayer = [[AVQueuePlayer alloc] initWithItems:items];
``` 
<br>
queue의 재생은 play함수를 사용한다. Queue Player는 각 아이템을 차례대로 재생한다. <br><br>
```[player play];```
