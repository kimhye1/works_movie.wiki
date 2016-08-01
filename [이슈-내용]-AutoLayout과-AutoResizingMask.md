constraint로 view의 배치를 지정하기 위해서는 
```
view.translatesAutoresizingMaskIntoConstraints = NO; 
```
를 해줘야하는 이유를 이해했다.<br><br> 
super 뷰의 크기에 따라 child뷰의 크기가 auto resizing되는 방식이 iOS의 예전 기본 방식이 었는데, <br>
auto layout이 도입되면서 auto resizing을 하는 부분이 컨스트레인트로 만들어지게 된다. <br>
따라서 auto resizing에 해당하는 컨스트레인트가 생성되지 않도록 설정을 해줘야만 내가 의도하는대로 컨스트레인트가 충돌나지 않고 설정 할 수 있다는 것을 알게 되었다.
