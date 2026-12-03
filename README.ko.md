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
- 겉날개, 콘크리트 및 얼음 제작 시 바닐라 용기 반환
- 기존 바닐라 조합법 및 자원 드롭 방식 유지

## 추가 조합법

총 84개의 대체 조합법을 제공합니다. 아래는 대표 이미지 47장이며, [전체 조합법 이미지](docs/images/recipes/)도 확인할 수 있습니다.

### 건축 블록

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>돌</b><br>
      <img src="docs/images/recipes/stone.png" alt="돌" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <b>매끄러운 블록</b><br>
      <img src="docs/images/recipes/smooth_stone.png" alt="매끄러운 블록" width="100%">
      <br>사암, 붉은 사암, 현무암, 석영 블록에도 적용됩니다.
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <b>응회암</b><br>
      <img src="docs/images/recipes/tuff.png" alt="응회암" width="50%">
    </td>
  </tr>
</table>

### 색깔 블록

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>유리</b><br>
      <img src="docs/images/recipes/glass.png" alt="유리" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <b>테라코타</b><br>
      <img src="docs/images/recipes/terracotta.png" alt="테라코타" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <b>콘크리트</b><br>
      <img src="docs/images/recipes/white_concrete.png" alt="콘크리트" width="50%">
      <br>콘크리트 가루에 물을 섞으면 콘크리트가 됩니다. 모든 16가지 색상에 적용됩니다.
    </td>
  </tr>
</table>

### 자연 블록

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>잔디 블록</b><br>
      <img src="docs/images/recipes/grass_block.png" alt="잔디 블록" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <b>회백토</b><br>
      <img src="docs/images/recipes/podzol.png" alt="회백토" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>균사체</b><br>
      <img src="docs/images/recipes/mycelium.png" alt="균사체" width="100%">
      <br>빨간색 버섯과 갈색 버섯 중 어느 것이든 사용할 수 있습니다.
    </td>
    <td align="center" valign="top">
      <b>뿌리내린 흙</b><br>
      <img src="docs/images/recipes/rooted_dirt.png" alt="뿌리내린 흙" width="100%">
      <br>진달래와 꽃이 핀 진달래 중 어느 것이든 사용할 수 있습니다.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>붉은 모래</b><br>
      <img src="docs/images/recipes/red_sand.png" alt="붉은 모래" width="100%">
    </td>
    <td align="center" valign="top">
      <b>자갈</b><br>
      <img src="docs/images/recipes/gravel.png" alt="자갈" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>심층암</b><br>
      <img src="docs/images/recipes/deepslate.png" alt="심층암" width="100%">
    </td>
    <td align="center" valign="top">
      <b>방해석</b><br>
      <img src="docs/images/recipes/calcite.png" alt="방해석" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>일반 광석</b><br>
      <img src="docs/images/recipes/iron_ore.png" alt="일반 광석" width="100%">
      <br>석탄, 철, 금, 레드스톤, 다이아몬드, 에메랄드에 해당 재료를 사용합니다.
    </td>
    <td align="center" valign="top">
      <b>심층암 광석</b><br>
      <img src="docs/images/recipes/deepslate_iron_ore.png" alt="심층암 광석" width="100%">
      <br>동일한 6종의 광석에 심층암을 사용합니다.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>구리 광석</b><br>
      <img src="docs/images/recipes/copper_ore.png" alt="구리 광석" width="100%">
    </td>
    <td align="center" valign="top">
      <b>심층암 구리 광석</b><br>
      <img src="docs/images/recipes/deepslate_copper_ore.png" alt="심층암 구리 광석" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>청금석 광석</b><br>
      <img src="docs/images/recipes/lapis_ore.png" alt="청금석 광석" width="100%">
    </td>
    <td align="center" valign="top">
      <b>심층암 청금석 광석</b><br>
      <img src="docs/images/recipes/deepslate_lapis_ore.png" alt="심층암 청금석 광석" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>네더 금 광석</b><br>
      <img src="docs/images/recipes/nether_gold_ore.png" alt="네더 금 광석" width="100%">
    </td>
    <td align="center" valign="top">
      <b>네더 석영 광석</b><br>
      <img src="docs/images/recipes/nether_quartz_ore.png" alt="네더 석영 광석" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>금이 박힌 흑암</b><br>
      <img src="docs/images/recipes/gilded_blackstone.png" alt="금이 박힌 흑암" width="100%">
    </td>
    <td align="center" valign="top">
      <b>싹 트는 자수정</b><br>
      <img src="docs/images/recipes/budding_amethyst.png" alt="싹 트는 자수정" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>얼음</b><br>
      <img src="docs/images/recipes/ice.png" alt="얼음" width="100%">
    </td>
    <td align="center" valign="top">
      <b>스펀지</b><br>
      <img src="docs/images/recipes/sponge.png" alt="스펀지" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <b>거미줄</b><br>
      <img src="docs/images/recipes/cobweb.png" alt="거미줄" width="50%">
    </td>
  </tr>
</table>

### 기능 블록

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>우는 흑요석</b><br>
      <img src="docs/images/recipes/crying_obsidian.png" alt="우는 흑요석" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <b>버섯불</b><br>
      <img src="docs/images/recipes/shroomlight_crimson.png" alt="버섯불" width="100%">
      <br>진홍빛 균과 뒤틀린 균을 자유롭게 대체하거나 하나의 조합법에 혼합하여 사용할 수 있습니다.
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>개구리불</b><br>
      <img src="docs/images/recipes/ochre_froglight.png" alt="개구리불" width="100%">
      <br>노란색, 연두색, 분홍색 염료에 따라 종류가 달라집니다.
    </td>
    <td align="center" valign="top">
      <b>종</b><br>
      <img src="docs/images/recipes/bell.png" alt="종" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <b>위더 스켈레톤 해골</b><br>
      <img src="docs/images/recipes/wither_skeleton_skull.png" alt="위더 스켈레톤 해골" width="50%">
    </td>
  </tr>
</table>

### 도구 및 유용한 아이템

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>겉날개</b><br>
      <img src="docs/images/recipes/elytra.png" alt="겉날개" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <b>말 갑옷</b><br>
      <img src="docs/images/recipes/iron_horse_armor.png" alt="말 갑옷" width="100%">
      <br>구리, 철, 금, 다이아몬드에 적용됩니다.
    </td>
  </tr>
</table>

### 전투

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>사슬 투구</b><br>
      <img src="docs/images/recipes/chainmail_helmet.png" alt="사슬 투구" width="100%">
    </td>
    <td width="50%" align="center" valign="top">
      <b>사슬 흉갑</b><br>
      <img src="docs/images/recipes/chainmail_chestplate.png" alt="사슬 흉갑" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>사슬 레깅스</b><br>
      <img src="docs/images/recipes/chainmail_leggings.png" alt="사슬 레깅스" width="100%">
    </td>
    <td align="center" valign="top">
      <b>사슬 부츠</b><br>
      <img src="docs/images/recipes/chainmail_boots.png" alt="사슬 부츠" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>삼지창</b><br>
      <img src="docs/images/recipes/trident.png" alt="삼지창" width="100%">
    </td>
    <td align="center" valign="top">
      <b>불사의 토템</b><br>
      <img src="docs/images/recipes/totem_of_undying.png" alt="불사의 토템" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <b>앵무조개 갑옷</b><br>
      <img src="docs/images/recipes/iron_nautilus_armor.png" alt="앵무조개 갑옷" width="50%">
      <br>구리, 철, 금, 다이아몬드에 적용됩니다.
    </td>
  </tr>
</table>

### 음식 및 음료

<table>
  <tr>
    <td width="50%" colspan="2" align="center" valign="top">
      <b>마법이 부여된 황금 사과</b><br>
      <img src="docs/images/recipes/enchanted_golden_apple.png" alt="마법이 부여된 황금 사과" width="50%">
    </td>
  </tr>
</table>

### 재료

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <b>실</b><br>
      <img src="docs/images/recipes/string.png" alt="실" width="100%">
      <br>16가지 색상의 양털 중 어느 것이든 사용할 수 있습니다.
    </td>
    <td width="50%" align="center" valign="top">
      <b>화약</b><br>
      <img src="docs/images/recipes/gunpowder.png" alt="화약" width="100%">
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <b>블레이즈 막대</b><br>
      <img src="docs/images/recipes/blaze_rod.png" alt="블레이즈 막대" width="100%">
    </td>
    <td align="center" valign="top">
      <b>가스트 눈물</b><br>
      <img src="docs/images/recipes/ghast_tear.png" alt="가스트 눈물" width="100%">
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <b>발광 먹물 주머니</b><br>
      <img src="docs/images/recipes/glow_ink_sac.png" alt="발광 먹물 주머니" width="50%">
    </td>
  </tr>
</table>

## 호환성

> **호환성 주의:** 모드 ID가 `sulfur_gunpowder`에서 `reciprime`으로 변경되었습니다. 이전 버전의 커스텀 아이템은 제거되었으며 자동 마이그레이션을 지원하지 않습니다. 업데이트 전 기존 월드를 백업하세요.

v2.1.0의 싱글플레이 및 멀티플레이 기능 테스트를 완료했습니다.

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
3. [GitHub Releases](https://github.com/zzong-mee/ReciPrime/releases)에서 `ReciPrime-2.2.0.jar`를 다운로드합니다.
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
- **v2.2.0**에서는 오버월드 확장을 통해 총 84개의 조합법을 제공합니다.
- 이전 버전의 개발 이력은 [CHANGELOG.md](CHANGELOG.md)에 정리되어 있습니다.
- 배포된 버전은 [Releases 페이지](https://github.com/zzong-mee/ReciPrime/releases)에서 확인할 수 있습니다.

## 라이선스

프로젝트에는 [CC0 1.0 Universal 라이선스](LICENSE)가 포함되어 있습니다.

---
<div align="center">

Minecraft Fabric 커뮤니티를 위한 모드

</div>
