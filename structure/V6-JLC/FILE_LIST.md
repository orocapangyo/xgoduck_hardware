# XGO-Duck V6-JLC 출력 파일 목록

- **구성**: XGO-Duck V6 · 1대분 · **V1.2 보드 케이스**(`V6_ENCLOSURE_FOR_V1P2.stl`) · V1/V1.1 케이스 및 롤러스케이트 제외
- **발주 기준**: 총 **39개 STL** (각 파일당 **1개씩**, 단위 `mm`, 배율 `100%`)
- **메시 상태**: 39개 전체 폐곡면(`watertight`) 검증 완료 (`parts.csv` 기준)
- **V5-JLC 대비**: 신규 (V6) **1개** · 변경 **15개** · 동일 **23개**

---

## 1. 소재·분류별 요약

| 소재/색상 | `01_size_pass` | `02_review` | 합계 | 총 부피 (`cm³`) |
| --- | ---: | ---: | ---: | ---: |
| `PLA_white` | 10 | 4 | 14 | 153.90 |
| `PLA_black` | 2 | 12 | 14 | 28.90 |
| `PLA_orange` | 4 | 3 | 7 | 98.62 |
| `TPU_90A` | 0 | 4 | 4 | 41.09 |
| **합계** | **16** | **23** | **39** | **322.51** |

## 2. `01_size_pass` (16개 — 최소 외곽 치수 충족)

원본 방향 외곽 치수 기준 충족(`PLA-P 30×30×10 mm`). 벽두께 및 공차 등 제조 검토 권장.

| # | 경로 | 수량 | 소재/색상 | 치수 X×Y×Z (mm) | 부피 (mm³) | V5-JLC 대비 | 비고 |
| ---: | --- | ---: | --- | --- | ---: | --- | --- |
| 1 | [V6_BATTERY.stl](01_size_pass/PLA_white/V6_BATTERY.stl) | 1 | `PLA_white` | `54.904 × 71.5 × 29.0` | 16,390.95 | 동일 | — |
| 2 | [V6_BODY_SHELL_LEFT.stl](01_size_pass/PLA_white/V6_BODY_SHELL_LEFT.stl) | 1 | `PLA_white` | `41.75 × 70.879 × 32.0` | 12,037.86 | 동일 | — |
| 3 | [V6_BODY_SHELL_RIGHT.stl](01_size_pass/PLA_white/V6_BODY_SHELL_RIGHT.stl) | 1 | `PLA_white` | `41.75 × 70.88 × 35.0` | 12,079.91 | 동일 | — |
| 4 | [V6_ENCLOSURE_FOR_V1P2.stl](01_size_pass/PLA_white/V6_ENCLOSURE_FOR_V1P2.stl) | 1 | `PLA_white` | `38.011 × 74.98 × 59.79` | 17,783.91 | 신규 (V6) | V1.2 보드용 백팩 케이스 |
| 5 | [V6_FACE.stl](01_size_pass/PLA_white/V6_FACE.stl) | 1 | `PLA_white` | `41.116 × 82.366 × 17.153` | 7,580.11 | 동일 | — |
| 6 | [V6_HEAD_SERVO_SUPPORT.stl](01_size_pass/PLA_white/V6_HEAD_SERVO_SUPPORT.stl) | 1 | `PLA_white` | `68.5 × 60.5 × 18.8` | 11,200.81 | 동일 | — |
| 7 | [V6_HEAD_SHELL.stl](01_size_pass/PLA_white/V6_HEAD_SHELL.stl) | 1 | `PLA_white` | `88.0 × 124.1 × 48.082` | 35,235.36 | 동일 | — |
| 8 | [V6_HEAD_YAW.stl](01_size_pass/PLA_white/V6_HEAD_YAW.stl) | 1 | `PLA_white` | `34.473 × 36.141 × 22.499` | 4,154.92 | 변경 | — |
| 9 | [V6_THIGH_LEFT_SHELL.stl](01_size_pass/PLA_white/V6_THIGH_LEFT_SHELL.stl) | 1 | `PLA_white` | `47.5 × 61.249 × 29.0` | 7,994.25 | 변경 | — |
| 10 | [V6_THIGH_RIGHT_SHELL.stl](01_size_pass/PLA_white/V6_THIGH_RIGHT_SHELL.stl) | 1 | `PLA_white` | `47.5 × 61.249 × 29.0` | 7,994.25 | 변경 | — |
| 11 | [V6_HIP_ROL_OUTPUT_01.stl](01_size_pass/PLA_black/V6_HIP_ROL_OUTPUT_01.stl) | 1 | `PLA_black` | `32.5 × 34.357 × 19.0` | 5,379.10 | 변경 | — |
| 12 | [V6_HIP_ROL_OUTPUT_02.stl](01_size_pass/PLA_black/V6_HIP_ROL_OUTPUT_02.stl) | 1 | `PLA_black` | `32.5 × 34.357 × 19.0` | 5,379.10 | 변경 | — |
| 13 | [V6_HEAD_BOTTOM.stl](01_size_pass/PLA_orange/V6_HEAD_BOTTOM.stl) | 1 | `PLA_orange` | `88.333 × 118.891 × 16.0` | 42,053.84 | 동일 | 내부 폐곡면 포함 (연결체 수 2) |
| 14 | [V6_JAW.stl](01_size_pass/PLA_orange/V6_JAW.stl) | 1 | `PLA_orange` | `88.0 × 67.697 × 30.1` | 15,730.99 | 동일 | — |
| 15 | [V6_LEFT_FOOT.stl](01_size_pass/PLA_orange/V6_LEFT_FOOT.stl) | 1 | `PLA_orange` | `40.203 × 54.0 × 26.4` | 17,390.75 | 동일 | — |
| 16 | [V6_RIGHT_FOOT.stl](01_size_pass/PLA_orange/V6_RIGHT_FOOT.stl) | 1 | `PLA_orange` | `40.204 × 54.0 × 26.4` | 17,390.78 | 동일 | — |

## 3. `02_review` (23개 — 최소 치수 미달, 업체 검토/직접 출력)

최소 치수 기준 미달(`PLA-P 30×30×10 mm`, `TPU 95A 30×30×15 mm`). 확대 금지.

| # | 경로 | 수량 | 소재/색상 | 치수 X×Y×Z (mm) | 부피 (mm³) | V5-JLC 대비 | 비고 |
| ---: | --- | ---: | --- | --- | ---: | --- | --- |
| 1 | [V6_BODY.stl](02_review/PLA_white/V6_BODY.stl) | 1 | `PLA_white` | `59.0 × 78.5 × 9.0` | 8,825.23 | 동일 | — |
| 2 | [V6_HEAD_PIT.stl](02_review/PLA_white/V6_HEAD_PIT.stl) | 1 | `PLA_white` | `35.0 × 27.249 × 18.0` | 3,867.61 | 변경 | — |
| 3 | [V6_SHANK_01.stl](02_review/PLA_white/V6_SHANK_01.stl) | 1 | `PLA_white` | `58.499 × 20.0 × 7.5` | 4,378.59 | 변경 | — |
| 4 | [V6_SHANK_02.stl](02_review/PLA_white/V6_SHANK_02.stl) | 1 | `PLA_white` | `58.499 × 20.0 × 7.5` | 4,378.59 | 변경 | — |
| 5 | [V6_FACE_CAMERA.stl](02_review/PLA_black/V6_FACE_CAMERA.stl) | 1 | `PLA_black` | `51.727 × 22.8 × 24.352` | 5,508.57 | 동일 | — |
| 6 | [V6_FACE_LIGHT.stl](02_review/PLA_black/V6_FACE_LIGHT.stl) | 1 | `PLA_black` | `9.507 × 9.51 × 7.9` | 413.95 | 동일 | — |
| 7 | [V6_FACE_TOF.stl](02_review/PLA_black/V6_FACE_TOF.stl) | 1 | `PLA_black` | `24.697 × 10.5 × 5.3` | 508.41 | 동일 | — |
| 8 | [V6_HIP_ROL_SHELL_01.stl](02_review/PLA_black/V6_HIP_ROL_SHELL_01.stl) | 1 | `PLA_black` | `23.0 × 40.0 × 1.0` | 618.60 | 변경 | — |
| 9 | [V6_HIP_ROL_SHELL_02.stl](02_review/PLA_black/V6_HIP_ROL_SHELL_02.stl) | 1 | `PLA_black` | `23.0 × 40.0 × 1.0` | 618.60 | 변경 | — |
| 10 | [V6_HIP_YAW_01.stl](02_review/PLA_black/V6_HIP_YAW_01.stl) | 1 | `PLA_black` | `23.0 × 24.311 × 25.8` | 3,095.71 | 변경 | — |
| 11 | [V6_HIP_YAW_02.stl](02_review/PLA_black/V6_HIP_YAW_02.stl) | 1 | `PLA_black` | `23.0 × 24.311 × 25.8` | 3,095.71 | 변경 | — |
| 12 | [V6_HIP_YAW_SUPPORT.stl](02_review/PLA_black/V6_HIP_YAW_SUPPORT.stl) | 1 | `PLA_black` | `57.0 × 38.0 × 3.0` | 1,510.89 | 변경 | 두께 1.0 → 3.0 mm 변경 |
| 13 | [V6_NECK_01.stl](02_review/PLA_black/V6_NECK_01.stl) | 1 | `PLA_black` | `10.0 × 20.0 × 3.5` | 404.03 | 동일 | — |
| 14 | [V6_NECK_02.stl](02_review/PLA_black/V6_NECK_02.stl) | 1 | `PLA_black` | `10.0 × 20.0 × 3.5` | 404.03 | 동일 | — |
| 15 | [V6_THIGT_SUPPORT_01.stl](02_review/PLA_black/V6_THIGT_SUPPORT_01.stl) | 1 | `PLA_black` | `44.0 × 57.75 × 1.0` | 979.97 | 변경 | — |
| 16 | [V6_THIGT_SUPPORT_02.stl](02_review/PLA_black/V6_THIGT_SUPPORT_02.stl) | 1 | `PLA_black` | `44.0 × 57.75 × 1.0` | 979.97 | 변경 | — |
| 17 | [V6_ANKLE_AXIS_01.stl](02_review/PLA_orange/V6_ANKLE_AXIS_01.stl) | 1 | `PLA_orange` | `10.0 × 9.998 × 3.0` | 218.38 | 동일 | — |
| 18 | [V6_ANKLE_AXIS_02.stl](02_review/PLA_orange/V6_ANKLE_AXIS_02.stl) | 1 | `PLA_orange` | `10.0 × 9.998 × 3.0` | 218.38 | 동일 | — |
| 19 | [V6_EYE.stl](02_review/PLA_orange/V6_EYE.stl) | 1 | `PLA_orange` | `30.009 × 29.836 × 16.6` | 5,612.30 | 동일 | — |
| 20 | [V6_FOOT_BOTTOM_TPU_01.stl](02_review/TPU_90A/V6_FOOT_BOTTOM_TPU_01.stl) | 1 | `TPU_90A` | `40.496 × 54.0 × 7.243` | 11,847.07 | 동일 | — |
| 21 | [V6_FOOT_BOTTOM_TPU_02.stl](02_review/TPU_90A/V6_FOOT_BOTTOM_TPU_02.stl) | 1 | `TPU_90A` | `40.496 × 54.0 × 7.243` | 11,847.07 | 동일 | — |
| 22 | [V6_MOUTH_BOTTOM_TPU.stl](02_review/TPU_90A/V6_MOUTH_BOTTOM_TPU.stl) | 1 | `TPU_90A` | `80.606 × 29.1 × 7.0` | 13,826.45 | 동일 | 메시 보정 (local_boundary_merge 0.05 mm) |
| 23 | [V6_MOUTH_UP_TPU.stl](02_review/TPU_90A/V6_MOUTH_UP_TPU.stl) | 1 | `TPU_90A` | `84.33 × 27.216 × 2.4` | 3,570.83 | 동일 | 메시 보정 (merge_vertices digits=5) |

## 4. 전체 상대 경로 목록 (복사용)

```text
01_size_pass/PLA_white/V6_BATTERY.stl
01_size_pass/PLA_white/V6_BODY_SHELL_LEFT.stl
01_size_pass/PLA_white/V6_BODY_SHELL_RIGHT.stl
01_size_pass/PLA_white/V6_ENCLOSURE_FOR_V1P2.stl
01_size_pass/PLA_white/V6_FACE.stl
01_size_pass/PLA_white/V6_HEAD_SERVO_SUPPORT.stl
01_size_pass/PLA_white/V6_HEAD_SHELL.stl
01_size_pass/PLA_white/V6_HEAD_YAW.stl
01_size_pass/PLA_white/V6_THIGH_LEFT_SHELL.stl
01_size_pass/PLA_white/V6_THIGH_RIGHT_SHELL.stl
01_size_pass/PLA_black/V6_HIP_ROL_OUTPUT_01.stl
01_size_pass/PLA_black/V6_HIP_ROL_OUTPUT_02.stl
01_size_pass/PLA_orange/V6_HEAD_BOTTOM.stl
01_size_pass/PLA_orange/V6_JAW.stl
01_size_pass/PLA_orange/V6_LEFT_FOOT.stl
01_size_pass/PLA_orange/V6_RIGHT_FOOT.stl
02_review/PLA_white/V6_BODY.stl
02_review/PLA_white/V6_HEAD_PIT.stl
02_review/PLA_white/V6_SHANK_01.stl
02_review/PLA_white/V6_SHANK_02.stl
02_review/PLA_black/V6_FACE_CAMERA.stl
02_review/PLA_black/V6_FACE_LIGHT.stl
02_review/PLA_black/V6_FACE_TOF.stl
02_review/PLA_black/V6_HIP_ROL_SHELL_01.stl
02_review/PLA_black/V6_HIP_ROL_SHELL_02.stl
02_review/PLA_black/V6_HIP_YAW_01.stl
02_review/PLA_black/V6_HIP_YAW_02.stl
02_review/PLA_black/V6_HIP_YAW_SUPPORT.stl
02_review/PLA_black/V6_NECK_01.stl
02_review/PLA_black/V6_NECK_02.stl
02_review/PLA_black/V6_THIGT_SUPPORT_01.stl
02_review/PLA_black/V6_THIGT_SUPPORT_02.stl
02_review/PLA_orange/V6_ANKLE_AXIS_01.stl
02_review/PLA_orange/V6_ANKLE_AXIS_02.stl
02_review/PLA_orange/V6_EYE.stl
02_review/TPU_90A/V6_FOOT_BOTTOM_TPU_01.stl
02_review/TPU_90A/V6_FOOT_BOTTOM_TPU_02.stl
02_review/TPU_90A/V6_MOUTH_BOTTOM_TPU.stl
02_review/TPU_90A/V6_MOUTH_UP_TPU.stl
```
