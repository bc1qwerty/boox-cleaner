# Boox Cleaner (v2.3)

Onyx Boox E-ink 기기의 블로트웨어를 지우고 반응 속도 관련 시스템 설정을 바꾸는 Windows 도구입니다(GUI/CLI). ADB 로 동작합니다.

![Windows](https://img.shields.io/badge/Windows-11-blue) ![Python](https://img.shields.io/badge/Python-3.13-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

## v2.3 변경 사항

- 성능 설정
  - 애니메이션 배율 0.0x: 창 전환·팝업 애니메이션을 꺼서 잔상을 줄이고 반응을 빠르게 합니다.
  - 로그 버퍼 16M: 시스템 로그 기록에서 생기는 CPU 병목을 줄입니다.
- Palma 2 Pro: Android 13-15 펌웨어 대응, Palma 전용 블로트웨어(카메라, 통신 관련 앱 등) 목록 보강.
- 핵심 패키지 보호(Hard-Skip): `com.onyx.kreader`, `com.onyx.android.ksync`, `com.onyx.dict` 등은 목록에서 체크해도 삭제하지 않고 건너뜁니다.

## 지원 기기

- Boox Palma 1 / 2 Pro
- Boox Leaf3 / Page
- Boox Poke / Note / Max 시리즈 (안드로이드 기반 모델)

## 사용 방법

### 1. USB 디버깅 켜기
- 기기 설정 > 단말기 정보 > 빌드 번호를 7번 눌러 개발자 옵션을 켭니다.
- 설정 > 개발자 옵션 > USB 디버깅을 켭니다.

### 2. 실행
- `BooxCleaner.exe` 를 실행합니다.
- 성능(Performance) 탭: '창 애니메이션 끄기', '로그 버퍼 확장' 등을 체크하고 적용(Apply)을 누릅니다.
- 앱(Apps) 탭: 지울 블로트웨어를 고르고 선택 항목 제거(Remove Selected)를 누릅니다.

## 복구 (부팅 루프)

이전 버전(v2.2 이하)으로 `kreader` 등을 지워 부팅 루프에 빠졌다면, ADB 가 연결된 상태에서 다음을 실행합니다.

```bash
adb shell cmd package install-existing --user 0 com.onyx.kreader
adb shell cmd package install-existing --user 0 com.onyx.android.ksync
adb shell cmd package install-existing --user 0 com.onyx.dict
adb reboot
```

## License
MIT License. 사용자 레벨(`--user 0`)에서만 동작하며, 공장 초기화하면 모든 변경이 원래대로 돌아갑니다.

---

# Boox Cleaner (v2.3) - English

Removes bloatware and changes responsiveness-related system settings on Onyx Boox E-ink devices over ADB (Windows, GUI/CLI).

## v2.3 changes
- Performance settings: animation scale 0.0x and a 16M log buffer.
- Palma 2 Pro: Android 13-15 firmware and Palma-specific apps.
- Critical packages (`kreader`, `ksync`, `dict`) are always skipped, even if selected, to prevent boot loops.
