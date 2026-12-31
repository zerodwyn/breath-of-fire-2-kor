# [SFC] 브레스 오브 파이어 2 한글패치

> **패치 파일은 블로그에서 배포합니다.**
> **▶ 다운로드: https://dwyn.tistory.com/8**

슈퍼패미콤 **브레스 오브 파이어 2 -사명의 아이-** 한글패치입니다. 슈퍼패미콤 실기에서 구동하는 것을 목표로 작업했습니다.

- 블로그 소개글: https://dwyn.tistory.com/8
- 최신 버전 다운로드: [블로그](https://dwyn.tistory.com/8)
- 버그 제보: [Issues → 버그 제보](../../issues/new/choose)
<!-- - 후원: https://litt.ly/dwyn -->

## 작업 사항 및 변경 이력

주요 작업 사항, 추가 기능, 변경 이력 등 자세한 내용은 **[블로그](https://dwyn.tistory.com/8)** 글을 참조해 주세요.

본 한글패치의 정보를 공유하실 때는 블로그 패치 글로 링크를 걸어 주세요.

## 적용 방법

1. [블로그](https://dwyn.tistory.com/8)에서 패치 파일을 받습니다.
2. 직접 가지고 계신 원본 ROM에 패치를 적용합니다.
   - 웹에서 적용: [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)
   - PC 프로그램: Delta Patcher, Floating IPS 등
3. 패치된 ROM을 에뮬레이터나 플래시카트로 실행합니다.

### 체크섬 확인

패치는 **헤더 없는 일본판 Rev 1 원본 ROM**(2,621,440바이트)에 적용해야 합니다. 패치 후 ROM은 4,194,304바이트로 커집니다.

| 구분 | CRC32 | MD5 | SHA1 |
|---|---|---|---|
| 원본 ROM (일본판 Rev 1) | `9B846E8C` | `9CFBB811463C24CBFB834941D1A73FFF` | `1062FB9E1F70E4855EDFB55811B93CEA55F918EB` |
| 패치 후 (v1.1, 4,194,304바이트) | `78BED723` | `00E7D7F62DF1A0E54061F885071F6AC4` | `47D0543A7248C8A5A5AA3F5D37BC2490C65846A0` |

- ROM Patcher JS에 ROM 파일을 넣으면 CRC32, MD5, SHA1이 바로 표시됩니다.
- 크기가 2,621,952바이트인 ROM은 512바이트 헤더가 붙은 파일이니, 헤더를 제거한 뒤 적용해 주세요.

> 패치 파일은 블로그에서만 배포합니다. ROM 파일이나 패치를 적용한 ROM은 배포하지 않으며, 요청에도 응하지 않습니다.
