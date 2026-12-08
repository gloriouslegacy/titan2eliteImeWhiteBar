# Titan 2 입력창 하단 흰 막대 없애기

Unihertz Titan 2 Elite에서 글자를 입력할 때 화면 맨 아래에 뜨는 흰 막대를 숨기는 방법이다. 루팅은 필요 없다.

```sh
adb shell settings put system hide_ime_caption_bar 1
```

되돌리기:

```sh
adb shell settings delete system hide_ime_caption_bar
```

## Android 17에서 SYM 특수문자 터치가 안 될 때

Android 17 펌웨어(V02.00.09)에서 흰 막대를 숨기면 Gless의 SYM 특수문자 창이 터치되지 않는다. 둘 중 하나를 고른 뒤 키보드를 다른 것으로 바꿨다가 돌아온다.

- 막대를 숨긴 채 쓰기: **터치 키보드 사용**을 켠다. 앱 화면이 키보드 창 높이만큼 줄어, SYM 창을 열면 입력창이 위로 올라올 수 있다. Kika 같은 다른 키보드로 바꾸면 화면 키보드가 뜰 수 있다.

  ```sh
  adb shell settings put secure show_ime_with_hard_keyboard 1
  ```

- 막대를 다시 표시하기: 위의 되돌리기 명령을 실행한다.

## 자세한 안내

원인, 설정별 화면 모습, adb 준비부터 확인까지의 순서, 주의할 점은 **[안내 페이지](https://gloriouslegacy.github.io/titan2eliteImeWhiteBar/titan2-ime-white-bar.html)** 에 정리돼 있다.

원본 파일: [titan2-ime-white-bar.html](https://github.com/gloriouslegacy/titan2eliteImeWhiteBar/blob/main/titan2-ime-white-bar.html)
