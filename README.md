**한국어** | [English](README.en.md)

# 히트 마스크 HDA — Hit Up · Hit Radial

## 개요

Houdini Copernicus에서 히트 이펙트용 흑백 마스크를 만드는 HDA 두 개입니다. **전체 시드 숫자만 바꾸면 모양이 다른 텍스처를 바로 뽑을 수 있습니다.** 결과는 1024×1024 TGA나 PNG로 저장합니다.

- **Hit Up**: 위로 튀는 부채꼴 히트
- **Hit Radial**: 가운데에서 사방으로 터지는 히트


<img src="docs/images/hit-mask-demo.gif" alt="Houdini에서 히트 마스크를 만드는 모습" width="760">

## 내용

### 시드만 바꿔서 뽑은 예시

아래 이미지는 전체 시드를 1부터 40까지 바꾸기만 한 결과입니다. 다른 값은 손대지 않았습니다. 왼쪽 위 숫자가 시드 번호이고, 시드는 1000까지 쓸 수 있습니다.

### Hit Up

![Hit Up의 시드 1~40 결과](docs/images/hit_up_seed_1-40.png)

### Hit Radial

![Hit Radial의 시드 1~40 결과](docs/images/hit_radial_seed_1-40.png)



## 사용

**HDA 파일 다운로드**

- Hit Up (위로 튀는 히트) · [Hit\_Up\_v001.hda](otls/Hit_Up_v001.hda)
- Hit Radial (사방으로 터지는 히트) · [Hit\_Radial\_v001.hda](otls/Hit_Radial_v001.hda)

받은 파일을 Houdini 사용자 설정 폴더의 `otls`에 넣고 Houdini를 다시 켜면, COP 네트워크에서 Tab을 누르고 `hit`를 검색해 쓸 수 있습니다.   
예시 : `C:\Users\<사용자이름>\Documents\houdini22.0\otls`


### 사용 방법

1. Copernicus 네트워크에서 Tab을 누르고 `hit`를 검색해 노드를 만듭니다.
2. **전체 시드**를 돌려 마음에 드는 모양을 고릅니다. 고른 모양의 실제 값이 아래 칸들에 자동으로 들어갑니다.
3. **1) 윤곽 → 2) 침식 → 3) 효과** 탭 순서로 다듬고, **Export** 탭에서 저장합니다.

> 시드를 다시 돌리면 직접 고친 칸도 새 값으로 바뀝니다. 시드를 먼저 고르고 나서 다듬어 주세요. 시드 0은 기본 모양입니다.

아래 캡처는 모두 전체 시드 42입니다.

### Hit Up

**1) 윤곽**

모서리 개수와 높이, 밑변 기울기로 부채꼴의 큰 모양을 잡습니다. 보기를 `1) 윤곽`으로 바꾸면 안내선을 보며 조정할 수 있습니다.

<img src="docs/images/use_up_1_outline.png" alt="Hit Up 윤곽 탭" width="760">

**2) 침식**

윤곽을 안쪽으로 파내 위쪽 가시를 만듭니다. 침식 탭의 시드를 바꾸면 윤곽은 유지되고 가시가 바뀝니다. 밑변도 파내려면 `아래 침식`을 켭니다.

<img src="docs/images/use_up_2_erode.png" alt="Hit Up 침식 탭" width="760">

**3) 효과**

**내부 그라데이션**은 램프로 밝기를 조절합니다. `모양`에서 부채꼴과 위아래 중에 고릅니다.

**줌 블러**는 중심에서 바깥으로 퍼지는 흐림입니다. `Strength`로 퍼지는 길이를, `Softness`로 부드러움을, `Blur Margin`으로 잘림 방지 여백을 조절합니다. 두 효과는 기본으로 꺼져 있고 체크박스로 켜며 함께 쓸 수 있습니다.

<img src="docs/images/use_up_3_effect.png" alt="Hit Up 효과 탭" width="760">

### Hit Radial

**1) 윤곽**

모서리 개수와 회전으로 중심에서 사방으로 퍼지는 큰 모양을 잡습니다. 보기를 `1) 윤곽`으로 바꾸면 안내선을 보며 조정할 수 있습니다.

<img src="docs/images/use_radial_1_outline.png" alt="Hit Radial 윤곽 탭" width="760">

**2) 침식**

윤곽을 안쪽으로 파내 가시를 만듭니다. 침식 탭의 시드를 바꾸면 윤곽은 유지되고 가시가 바뀝니다. 더 작은 가시를 추가하려면 `작은 가시`를 켭니다.

<img src="docs/images/use_radial_2_erode.png" alt="Hit Radial 침식 탭" width="760">

**3) 효과**

**내부 그라데이션**은 램프로 모양 안쪽의 밝기를 조절합니다.

**줌 블러**는 중심에서 바깥으로 퍼지는 흐림입니다. `Strength`로 퍼지는 길이를, `Softness`로 부드러움을, `Blur Margin`으로 잘림 방지 여백을 조절합니다. 두 효과는 기본으로 꺼져 있고 체크박스로 켜며 함께 쓸 수 있습니다.

<img src="docs/images/use_radial_3_effect.png" alt="Hit Radial 효과 탭" width="760">

### Export

파일 형식(TGA / PNG)과 경로를 확인하고 `저장`을 누릅니다. 기본 이름에는 시드 번호가 붙습니다(예: `Hit_Up_s0042.tga`). 켜 둔 효과까지 함께 저장됩니다.

<img src="docs/images/use_export.png" alt="Houdini Export 탭" width="480">

|  | 최종 마스크 | 1) 윤곽 | 2) 침식 (안내선 겹침) |
| --- | --- | --- | --- |
| **보기 메뉴** | <img src="docs/images/view_up_1_final_v2.png" alt="최종 마스크" width="220"> | <img src="docs/images/view_up_2_outline_v2.png" alt="윤곽" width="220"> | <img src="docs/images/view_up_3_erode_v2.png" alt="침식 안내선" width="220"> |
