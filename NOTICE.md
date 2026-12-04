# NOTICE — 자료에 관한 고지

이 저장소의 라이선스는 둘로 나뉜다.

| 대상 | 라이선스 |
|---|---|
| 코드 — 대시보드의 HTML·CSS·JavaScript, 노트북, 스크립트 | [MIT](LICENSE) |
| 이 저장소가 만든 데이터·글·그림 — 연계표 추정, 지표, 논문·방법 문서, 그림 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko) |

CC BY 4.0을 따르는 것을 쓰거나 다시 배포할 때는 Pilsun Choi와 이 저장소를 출처로 밝힌다.
아래 원자료는 어느 쪽의 대상도 아니며 각 제공기관의 조건을 따른다. 원자료에서 온 값은
그 조건도 함께 따르고, 원자료의 조건이 더 엄격하면 그것이 앞선다.

| 자료 | 제공 | 조건 |
|---|---|---|
| OECD ICIO 2025판, TiVA 2025판 | OECD (STI) | OECD 이용약관의 데이터 조항 — **출처표시 의무** |
| ISIC Rev.4 분류 구조 | UN 통계국 | 공개 |
| KSIC 11차·10차, 차수 간 연계표 | 국가데이터처(옛 통계청) | 공공누리 — 출처표시 의무 |

## 배포되는 DB 파일

DB 실물은 이 저장소에 없고 GitHub Releases로 배포된다. 그 파일도 이 저장소의 라이선스(MIT, CC BY 4.0) 대상이 아니며, 위 원자료의 조건을 그대로 따른다.

전체판(`gvc.duckdb`)에는 OECD ICIO 원표의 값이 그대로 들어 있다(`fact_icio_z`·`fact_icio_fd`·`fact_icio_va`). 축소판(`gvc_lite.duckdb`)에는 `fact_icio_va`와 그것으로 계산한 지표가 들어 있다.
OECD 이용약관의 데이터 조항(2024-07-01 개정)은 출처를 밝히는 조건으로 내려받기·가공·재배포를 허용하고, 다시 배포할 때 받는 사람에게도 같은 출처표시 의무를 지우게 한다.
**이 DB를 쓰거나 다시 배포할 때는 OECD ICIO 2025판을 출처로 밝히고, 받는 사람에게도 같은 의무를 알린다.**
이용약관: <https://www.oecd.org/en/about/terms-conditions.html>

## 우리가 만든 대응

`map_ksic_isic`와 `map_ksic_icio`는 공표된 연계표가 아니다. 통계청이 KSIC↔ISIC 연계표를
내지 않으므로 이 저장소가 만든 대응이며, 통계청·OECD의 공식 판단이 아니다.
코드마다의 근거는 두 표의 `note` 열에 있고,
만든 방법은 사이트의 「분류 연계」 탭(<https://pilsunchoi.github.io/GVC/>)에 있다.
재배포하거나 인용할 때는 추정임을 함께 밝힌다.

---

This repository is licensed in two parts: the code under the MIT licence in
`LICENSE`, and the data, text and figures created here under CC BY 4.0
(https://creativecommons.org/licenses/by/4.0/). Neither covers the third-party source data. The underlying statistical data remains subject to the terms of its
providers (OECD, UN Statistics Division, Statistics Korea / MODS). The full database file
released here contains the OECD ICIO source tables; under the data clause of the OECD Terms
and Conditions they may be redistributed and adapted provided the OECD is credited, and
anyone who redistributes them must pass on the same attribution requirement.
The KSIC-to-ISIC/ICIO concordances are this repository's own estimate, not an official
determination.
