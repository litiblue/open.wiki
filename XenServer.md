설치 끝난 뒤 계속 `boot0000`어쩌구 에러가 남

https://help.ubuntu.com/community/MactelSupportTeam/AppleIntelInstallation
- 위 링크를 참고하여 피티션을 모두 날림

https://gist.github.com/thuandt/7235099
- 위 링크를 참고하여 부팅 USB를 만들었음
- rufus를 사용했고 설명대로(아래처럼) 파일명을 바꿈
```
mv boot/isolinux/isolinux.cfg boot/isolinux/syslinux.cfg
mv boot/isolinux boot/syslinux
mv syslinux.cfg syslinux.cfg.bak
```

설치 중 128GB 짜리 SSD는 선택하지 말고 HDD만 선택해야 함