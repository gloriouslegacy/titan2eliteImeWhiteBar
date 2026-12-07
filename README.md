# Titan 2 입력창 하단 흰 막대 없애기

Unihertz Titan 2 Elite에서 글자를 입력할 때 화면 맨 아래에 뜨는 흰 막대를 숨기는 방법이다. 루팅은 필요 없다.

```sh
adb shell settings put system hide_ime_caption_bar 1
```

되돌리기:

```sh
adb shell settings delete system hide_ime_caption_bar
```

## 자세한 안내

원인, 설정별 화면 모습, adb 준비부터 확인까지의 순서, 주의할 점은 **[안내 페이지](https://gloriouslegacy.github.io/titan2eliteImeWhiteBar/titan2-ime-white-bar.html)** 에 정리돼 있다.

원본 파일: [titan2-ime-white-bar.html](https://github.com/gloriouslegacy/titan2eliteImeWhiteBar/blob/main/titan2-ime-white-bar.html)
