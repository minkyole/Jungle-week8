<div align="center">

# 🌑 Week 08 · Shadow Map · PCF / PCSS

**라이트 종류별 그림자와 필터링**

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![DirectX 11](https://img.shields.io/badge/DirectX_11-107C10?style=for-the-badge&logo=xbox&logoColor=white)
![HLSL](https://img.shields.io/badge/HLSL-5E5E5E?style=for-the-badge)
![ImGui](https://img.shields.io/badge/ImGui-1E1E1E?style=for-the-badge)

*크래프톤 정글 게임테크랩 4기 · 8주차 · 팀 프로젝트*

</div>

---

## 📖 소개

Directional · Spot · Point 라이트 그림자를 만들고, 가장자리를 부드럽게 하는 필터링을 구현했습니다. 저는 **Spot 섀도우맵과 PCF · PCSS 필터링 전반**을 맡았습니다.

## 🙋 내가 맡은 부분

| | 기⁠능 | 내⁠용 |
|:---:|---|---|
| 🗺️ | **Shadow Map** | Spot Light 섀⁠도⁠우⁠맵, Shadow Atlas 병⁠합 |
| 🌫️ | **필⁠터⁠링** | PCF(Directional · Spot · Point), PCSS, Soft Transition, CSM PCF/PCSS |
| ⚡ | **최⁠적⁠화** | Gather 3x3 / 5x5, Texture2DArray 기⁠반 샘⁠플⁠링 |

> 📂 **주요 파일:** `UberLit.hlsl`, `Renderer.*`, `SettingsPanel.cpp`

## 🔁 동작 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[라이트별<br/>Shadow Depth<br/>Pass] --> B[Shadow Atlas ·<br/>Texture2DArray]
    B --> C[UberLit<br/>셰이더에서<br/>샘플링]
    C --> D{필터}
    D --> E[PCF<br/>Gather 3x3 ·<br/>5x5]
    D --> F[PCSS<br/>블로커 탐색 →<br/>반그림자 크기]
    E --> G[부드러운<br/>그림자]
    F --> G
```

## 🚀 빌드 및 실행

```bat
SlnGenerator.bat
```

생성된 `Hitori.slnx`를 Visual Studio 2022로 열고 빌드합니다. (Windows · x64)

## 👥 팀

| 팀⁠원 | 내 커⁠밋 |
|---|:---:|
| VirtualExplorer7613, Hminnim, minkyole, 2eelee | 17개 (merge 제⁠외) |

> 🏷️ 최종 제출본: [v1.0](https://github.com/minkyole/Jungle-week8/releases/tag/v1.0)

---

<div align="center">

[📚 전체 주차 보기 · Jungle-TechLab](https://github.com/minkyole/Jungle-TechLab)

</div>
