Collection View에서 Cell을 재활용함에 따라 선택되지 않은 Cell이 선택된 것 처럼 표시되게 된 이슈가 발생했다.<br>
구체적으로, 셀을 선택하면 이미지에 테두리가 표시되도록 구현을 했는데,<br> 
실제 구동을 했을 때 내가 현재 화면에서 특정 셀을 선택하고 화면을 스크롤 하면, 선택되지 않은 셀인데도 테두리가 표시돼 있는 셀이 있었다.<br>
이런 상황이 발생하는 이유는 cell을 재사용함에 따라 
... 작성중

```
cell.layer.borderColor = (cell.selected) ? [UIColor yellowColor].CGColor : nil;
cell.layer.borderWidth = (cell.selected) ? 5.0f : 0.0f;
```

