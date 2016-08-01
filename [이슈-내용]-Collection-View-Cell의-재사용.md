Collection View의 Cell이 재사용 되는 메커니즘에 대한 이해.<br> 
예를 들어서 컬렉션 뷰가 1000개의 사진 이미지를 표시해야 한다고 할 때, <br>
한 번에 사용자에게 보여지게 되는 셀들은 화면의 제약 때문에 몇 개 되지 않는다.<br> 
그런데 화면에서 나타났다가 사라지는 수많은 셀들을 모두 만들어 둔다면 비효율 적일 것이다.<br>
대신 몇 개의 셀만 생성해 놓고 적절히 셀들을 재사용 한다면 훨씬 효율적일 것이다.<br> 
따라서
```
collectionView:cellForRowAtIndexPath:
```
메소드에서 cell객체를 직접 생성하는 것이 아니라,<br> 
Collection view에 cell객체를 등록해놓고 Collection view가 알아서 재사용할 cell이 없으면 객체를 생성해서 건내주고,<br> 
재사용할 cell이 있으면 그 cell을 건내주도록 
```
dequeueReusableCellWithReuseIdentifier:forIndexPath: 
```
메소드를 이용해야하는 이유를 이해하게 되었다.<br> 
또한 Collection View에 여러가지 타입의 Cell이 들어올 수 도 있으므로 이를 구분 할 수 있도록 ```reuseableIdentifier```를 매개변수로 전달해야한다는 점도 이해하였다.