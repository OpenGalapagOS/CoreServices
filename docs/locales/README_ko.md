# CoreServices

**GalapagOS의 앱이 시스템에 묻는 일입니다.**

[English](../../README.md) · **한국어**

> CoreServices는 독립 구현인 GalapagOS의 한 부분입니다. Apple Inc.와 제휴하거나 Apple의 승인이나 후원을
> 받지 않았습니다. [상표](#상표)를 보십시오.

## 무엇인가

이 파일을 어느 앱이 여는지, 이 인증서가 맞는지, 네트워크가 있는지, 어떤 장치가 있는지 같은 물음입니다.
이 레포는 그 물음에 답하는 프레임워크와 그 뒤의 서비스를 맡습니다.

[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS)는 부분들을 합치고 저마다의 판을 고정하는
레포입니다.

## 상태

아직 쓴 것이 없습니다. 창이 있는 첫 macOS 앱과 함께 씁니다. IOKit은 그리기에 필요해서 가장 먼저 옵니다.

## 담는 것

| 부분 | 하는 일 |
|---|---|
| LaunchServices, UniformTypeIdentifiers | 설치된 앱의 목록과 실행, 파일 형식마다 어느 앱이 여는지입니다 |
| Security | 인증서, 서명, 키체인입니다 |
| SystemConfiguration | 네트워크의 상태와 설정입니다 |
| mDNSResponder | 이름 찾기입니다 |
| IOKit | 장치를 찾고 여는 일 가운데 앱 쪽입니다 |

## 시작하는 곳

| 부분 | 소스 |
|---|---|
| Security, SystemConfiguration(configd), mDNSResponder, IOKit(IOKitUser) | Apple이 공개한 소스를 고정한 판으로 받아 작은 패치를 댑니다. 소스는 받아 오고 이 레포에 넣지 않습니다 |
| LaunchServices, UniformTypeIdentifiers | 여기서 새로 씁니다 |

## 경계

- **프레임워크마다 폴더가 따로 있고**, 저마다 따로 짓고 시험합니다.
- **네트워크에 대한 답은 바깥 컴퓨터에서 옵니다.** 상태도 이름 찾기도 DSX를 거칩니다.
- **CFNetwork는 `URLSession` 이 있는 Foundation 레포에 있습니다.** Security와 SystemConfiguration을 공개된 API로 부릅니다.
- **데스크톱에 주는 앱의 약속은 LaunchServices입니다.** 설치된 앱의 목록, 실행, 파일 형식입니다.

## 기여

일은 `develop` 브랜치에서 하고, `main` 은 PR로 받습니다. PR은 `develop` 에 열어 주십시오. commit 하나에
변경 하나를 담고, 동작이 바뀌면 시험을 함께 넣습니다.

## 라이선스

여기서 쓴 것은 [Apache-2.0](../../LICENSE)입니다. 패치는 고치는 파일의 라이선스를 따르고, Apple 소스의 대부분은
Apple Public Source License 2.0입니다. 받아 오는 소스는 저마다의 라이선스를 지킵니다.

## 상표

Apple과 macOS는 미국과 그 밖의 나라에 등록된 Apple Inc.의 상표입니다.
여기서는 CoreServices가 무엇과 호환되는지 말하는 데만 씁니다.
