

### Q1. 광고 수신이 되지 않을때는 어떻게 하나요?

AdFit은 유효 광고의 100% 노출을 보장하지 않습니다. 유효 광고 노출율은 송출 가능한 광고의 총 수량과 광고 호출수에 따라 달라지게 됩니다. 광고의 총 수량은 한정되어 있으나, 이에 비해 광고의 호출수가 많기 때문에 유효 광고의 수신에 실패하는 경우가 자주 발생할 수 있습니다. 또한 시간대나 앱의 종류, 날짜에 따라서도 노출 가능한 광고의 수가 달라질 수 있습니다.

### Q2. 인터넷(3G 또는 WIFI)이 연결되지 않을 경우에 어떻게 하나요?

내부적으로 인터넷 연결이 끊기면 광고 송출이 자동으로 중지되고, 연결되면 자동으로 광고 송출을 시작하게 됩니다.

### Q3. 광고 영역이 텅 비어보입니다. 애드핏 버그 아닌가요?

최초 광고를 내려받기 전 까지는 광고 요청에 시간이 걸리기 때문에 잠시 비어있을 수 있습니다.

어떠한 사유로 광고 내려받기가 실패할 경우에는 AdListener 인터페이스의 onAdFailed 를 설정해 필요한 기능을 앱에 맞게 설정하시면 됩니다.

### Q4. 시스템 앱에서 Expandable 광고가 보이지 않습니다. 왜 그런건가요?

키보드 앱과 같은 시스템 앱에서는 기존 광고 영역을 자유롭게 변경하기 어려운 관계로 Expandable(확장형) 광고를 보여주기 어렵습니다. 따라서 시스템 앱에서는 단순 클릭형 배너만 노출됩니다.

### Q5. Build PATH 에 라이브러리가 있는데도 앱 사용시 오류가 납니다.

Android Tools 버전 17 부터는 libs 폴더에 있는 라이브러리는 앱에 자동으로 포함됩니다.

만약 libs 폴더에 있지 않은 경우에는 해당 라이브러리가 Export 되고 있는지 반드시 확인해야 합니다.

### Q6. 2.3.0 이후 SDK로 변경하면 구글 광고 ID를 SDK 내에서 생성해주는건지 답변부탁드립니다.

SDK 내에서 Google 광고 ID를 생성해주지는 않습니다.

앱에서 Google 광고 ID를 추출할 수 있으면 해당 ID를 사용하는 것 뿐입니다.

앱을 빌드시, 반드시 Google Play Service SDK를 함께 넣어주셔야만 Google 광고 ID를 사용할 수 있습니다.

Google Play Service SDK 설정과 관련해 보다 자세한 사항은 [Setting Up Google Play Services](http://developer.android.com/google/play-services/setup.html) 페이지를 참고하면 될 것 같습니다.

[^1]: http://tools.android.com/recent/dealingwithdependenciesinandroidprojects
[^2]: https://developer.android.com/google/play-services/setup.html?hl=ko

### Q7. 3.0.0 이후 에러 코드는 어떻게 되나요?

AdListener 의 onAdFailed(int code) 에서 확인할 수 있습니다.

code = 101, 필수 권한을 추가하지 않은 경우 전달되는 에러

code = 201, AdFit으로부터 발급받은 유효한 client id가 없거나 틀린경우 전달되는 에러이다.

code = 202, 광고 요청 도중 전달되는 에러. 보통 일시적인 네트워크 오류일 경우 발생한다.

code = 301, 해당 애플리케이션에 유효하지 않은 광고가 수신된 경우 전달되는 에러.

code = 302, 광고는 정상적으로 요청했으나 광고서버에서 보내줄 광고가 없는 경우. (NO_AD)

code = 501, 광고를 보여줄 수 없는 경우에 호출된다.

code = 601, SDK 내부에서 발생된 에러이다. SDK 배포자에게 알려주어 처리되도록 해야한다.
