## 💻 사용자 행동 모니터링
`Firebase Analytics` 를 사용하여 사용자들의 행동을 파악한다.

### 📂 로깅 전략
- 사용자가 `어떤 흐름`으로 앱을 사용하는지 파악한다.
  - 홈 화면에서 어떤 화면으로 이동을 가장 많이 하는가?
  - 포켓몬 상세 화면과 특성 화면 간의 이동을 자주 하는가?
  
- 사용자가 `의도한 대로` 기능을 잘 이용하는 지 파악한다.
  - 포켓로그 바로가기 기능의 위치 선정이 잘 되었는가?
  - 앱 상단의 더보기 버튼을 잘 인지하여 눌러보는가?


### 📂 로그 메세지
가독성을 위해 `매개변수`에 어떤 이벤트인지 나타내는 `prefix`를 붙인다.
- `Nav_` : 화면 이동 흐름을 파악하고자 할 때 사용한다.
  - 만약 `B` 화면으로 이동하는 경우의 수가 여러 개라면, 어디 화면에서 넘어왔는지도 같이 표기한다.
- `CLick_` : 어떤 요소를 클릭하는 경우를 파악하고자 할 때 사용한다.
- `Screen_` : Fragment의 경우, Firebase에서 자동으로 view 데이터를 수집하지 못하기 때문에 코드에서 직접 설정해주어야 한다.
  - Activity 는 Firebase 에서 자동으로 수집하는 데이터 형식에 따른다.

<img width="300" alt="image" src="https://github.com/user-attachments/assets/f2330833-0b86-4182-8497-70feb95cb246">


<br>

## 💻 비정상 종료
`Firebase Crashlytics`를 사용하여 어떤 Exception으로 인하여 비정상 종료가 발생했는지 파악한다.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/cb1ef178-38b7-4b77-bbb3-0854c0bcf824">
