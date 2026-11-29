<div align="center">

<img src="docs/images/reciprime_logo.png" alt="ReciPrime logo" width="160">

# ReciPrime

**바닐라에서 프라임으로.**

[![최신 릴리스](https://img.shields.io/github/v/release/zzong-mee/ReciPrime?label=release)](https://github.com/zzong-mee/ReciPrime/releases/latest)
[![빌드](https://github.com/zzong-mee/ReciPrime/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/zzong-mee/ReciPrime/actions/workflows/build.yml)
[![라이선스: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-blue)](LICENSE)
[![총 다운로드](https://img.shields.io/github/downloads/zzong-mee/ReciPrime/total?label=downloads)](https://github.com/zzong-mee/ReciPrime/releases)

[English](README.md) · **한국어**

[최신 버전 다운로드](https://github.com/zzong-mee/ReciPrime/releases/latest) · [변경 내역](CHANGELOG.md) · [문제 제보](https://github.com/zzong-mee/ReciPrime/issues)

</div>

## 모드 소개

**ReciPrime**은 Minecraft Java Edition **26.3**용 바닐라 친화적 Fabric 모드로, 대체 조합법과 새로운 자원 획득 방법을 제공합니다.

바닐라 마인크래프트의 균형과 정체성을 유지하면서 제작의 가능성을 확장하고, 기존 생존 플레이의 흐름을 해치지 않으면서 익숙한 아이템을 얻는 새로운 방법을 제시합니다.

ReciPrime이라는 이름은 조합법을 뜻하는 **Recipe**와 수학의 프라임 기호(′)를 결합한 것으로, 기존 조합법에서 새로운 가능성을 유도한다는 의미를 담고 있습니다.

## 주요 기능

- 바닐라 마인크래프트 아이템만 사용하는 대체 조합법
- 커스텀 아이템 및 전용 크리에이티브 탭 미사용
- 모든 추가 조합법의 레시피북 해금 지원
- 일반 제작대 및 자동 제작기 지원
- 가스트 눈물과 겉날개 제작 시 유리병 반환
- 기존 바닐라 조합법 및 자원 드롭 방식 유지

## 추가 조합법

| 아이템 | 생산량 | 조합 방식 |
|---|---:|---|
| 화약 | 8개 | 비정형 |
| 가스트 눈물 | 1개 | 정형 (2가지 방향) |
| 우는 흑요석 | 1개 | 정형 |
| 마법이 부여된 황금 사과 | 1개 | 정형 |
| 불사의 토템 | 1개 | 정형 |
| 겉날개 | 1개 | 정형 |
| 블레이즈 막대 | 1개 | 정형 |
| 위더 스켈레톤 해골 | 1개 | 정형 |
| 버섯불 | 1개 | 정형 (두 종류의 균 사용 가능) |
| 금이 박힌 흑암 | 1개 | 정형 |

바닐라 아이템 10종에 대한 총 11개의 조합법을 제공합니다.

### 조합법 미리보기

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>화약</b><br>
      <img src="docs/images/recipes/gunpowder.png" alt="화약 조합법" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <b>가스트 눈물</b><br>
      <img src="docs/images/recipes/ghast_tear.png" alt="가스트 눈물 조합법" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>우는 흑요석</b><br>
      <img src="docs/images/recipes/crying_obsidian.png" alt="우는 흑요석 조합법" width="100%">
    </td>
    <td align="center" valign="top">
      <b>마법이 부여된 황금 사과</b><br>
      <img src="docs/images/recipes/enchanted_golden_apple.png" alt="마법이 부여된 황금 사과 조합법" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>불사의 토템</b><br>
      <img src="docs/images/recipes/totem_of_undying.png" alt="불사의 토템 조합법" width="100%">
    </td>
    <td align="center" valign="top">
      <b>겉날개</b><br>
      <img src="docs/images/recipes/elytra.png" alt="겉날개 조합법" width="100%">
    </td>
  </tr>
</table>

### 네더 확장 (v2.1.0)

네더 자원의 활용도를 높이는 4개의 신규 조합법을 제공합니다.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>블레이즈 막대</b><br>
      <img src="docs/images/recipes/blaze_rod.png" alt="블레이즈 막대 조합법" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <b>위더 스켈레톤 해골</b><br>
      <img src="docs/images/recipes/wither_skeleton_skull.png" alt="위더 스켈레톤 해골 조합법" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>버섯불 (진홍빛 균)</b><br>
      <img src="docs/images/recipes/shroomlight_crimson.png" alt="진홍빛 균을 사용하는 버섯불 조합법" width="100%">
    </td>
    <td align="center" valign="top">
      <b>버섯불 (뒤틀린 균)</b><br>
      <img src="docs/images/recipes/shroomlight_warped.png" alt="뒤틀린 균을 사용하는 버섯불 조합법" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <b>금이 박힌 흑암</b><br>
      <img src="docs/images/recipes/gilded_blackstone.png" alt="금이 박힌 흑암 조합법" width="50%">
    </td>
  </tr>
</table>

버섯불 조합법에서는 진홍빛 균과 뒤틀린 균을 자유롭게 대체하거나 혼합하여 사용할 수 있습니다.

## 호환성

> **호환성 주의:** 모드 ID가 `sulfur_gunpowder`에서 `reciprime`으로 변경되었습니다. 이전 버전의 커스텀 아이템은 제거되었으며 자동 마이그레이션을 지원하지 않습니다. 업데이트 전 기존 월드를 백업하세요.

싱글플레이 기능 테스트를 완료했습니다. v2.1.0의 전용 서버 및 멀티플레이 호환성은 아직 검증하지 않았습니다.

## 설치 요구 사항

| 구성 요소 | 요구 버전 |
|---|---|
| Minecraft Java Edition | **26.3** |
| Fabric Loader | **0.19.5 이상** |
| Fabric API | **0.166.2+26.3** (모드 빌드 기준 버전) |
| Java | **25 이상** |
| 설치 위치 | **서버와 클라이언트 양쪽** |

## 설치 방법

1. Minecraft 26.3용 **Fabric Loader**를 설치합니다.
2. **Fabric API**를 설치합니다.
3. [GitHub Releases](https://github.com/zzong-mee/ReciPrime/releases)에서 `ReciPrime-2.1.0.jar`를 다운로드합니다.
4. 서버와 클라이언트 **양쪽**의 `mods` 폴더에 모드 JAR와 Fabric API를 넣습니다.
5. Fabric 환경에서 마인크래프트 또는 전용 서버를 실행합니다.

설치할 파일은 일반 모드 JAR입니다. 소스 코드가 담긴 `-sources.jar`는 설치하지 마세요.

## 소스 코드 빌드

개발 환경에 Java 25가 필요합니다.

```bash
# macOS / Linux
./gradlew build
```

```bat
REM Windows
gradlew.bat build
```

빌드 결과물은 `build/libs/` 폴더에서 확인할 수 있습니다.

## 버전 및 변경 내역

- **v1.0.0**은 Sulfur Gunpowder라는 이름으로 출시된 최초 정식 안정 버전입니다.
- **v2.0.0**에서는 ReciPrime으로 브랜드를 변경하고 바닐라 아이템 중심의 조합법을 제공합니다.
- **v2.1.0**에서는 네더 확장을 통해 4개의 신규 조합법을 제공합니다.
- 이전 버전의 개발 이력은 [CHANGELOG.md](CHANGELOG.md)에 정리되어 있습니다.
- 배포된 버전은 [Releases 페이지](https://github.com/zzong-mee/ReciPrime/releases)에서 확인할 수 있습니다.

## 라이선스

프로젝트에는 [CC0 1.0 Universal 라이선스](LICENSE)가 포함되어 있습니다.

---
<div align="center">

Minecraft Fabric 커뮤니티를 위한 모드

</div>
