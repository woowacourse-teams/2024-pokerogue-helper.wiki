## 1. 대체 레이아웃

사용자가 가로 모드로 봤을 때 불편해할 수 있는 화면은 별도의 layout 파일을 만들었다.

```
res/layout/activity_main.xml     # 세로모드
res/layout-land/activity_main.xml    # 가로모드
```

- 예시) 배틀 선택 화면

https://github.com/user-attachments/assets/d677c6d9-aeec-4374-bc53-b2c1cb653fa0

## 2. dimen 활용

컴포넌트(TextView, Button, ImageView)의 크기나 Padding이 디자인적으로 어색할 때 별도의 dimen 파일을 만들었다.  
안드로이드 권장 구분 사항을 참고하여 기기의 가로/세로 길이가 모두 600dp 가 넘으면 태블릿 dimension 이라고 판단했다.

<image width="700" src="https://github.com/user-attachments/assets/00584ef7-ed6b-42bc-a40d-f0e128f5ba66" />

```
res/values/dimens.xml           # 폰 (가로 너비 600dp 미만)
res/values-sw600dp/dimens.xml    # 태블릿 (가로/세로 너비 600dp 이상)
```

> 왜 거꾸로 나오지 ?

[Screen_recording_20241024_110722.webm](https://github.com/user-attachments/assets/34c6ae81-ddd1-4a6a-9e7d-154f6b80461a)
