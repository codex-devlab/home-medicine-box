# 우리집 약장 (Home Medicine Box)

집에 있는 상비약·영양제 재고와 유통기한을 기록하고, **이번에 살 것**을 정리하는 단일 파일 웹앱입니다.

- 외부 CDN·라이브러리 없음. `index.html` 파일 하나로 동작합니다.
- 기록은 브라우저 `localStorage`에만 저장됩니다. 서버·계정·전송 없음.
- 처음 열면 일반 가정용 기본 세트 6종(해열진통제, 종합감기약, 소화제, 상처 연고, 지사제, 비타민D)이 들어 있습니다. 필요 없으면 삭제하거나 수정하세요.

## 기능

- 품목별 이름·성분·용도·규격, 복용자, 메모
- 유통기한 D-day 표시 (30일 이내 강조, 지난 것은 만료)
- 재고 상태(여유 / 거의 다 씀 / 없음)
- **이번에 살 것** 체크 → 구매 목록으로 모아 **클립보드 복사**
- 검색(이름·성분·용도), 분류·구매·보유 필터
- 품목 추가·수정·삭제

## 쓰는 법

1. `index.html`을 브라우저로 엽니다. (또는 정적 호스팅에 올립니다)
2. 카드를 눌러 유통기한·복용자·메모를 채웁니다. 입력하면 바로 저장됩니다.
3. 다 쓴 약은 ‘이번에 살 것’을 눌러 구매 목록에 담고, 아래 버튼으로 목록을 복사합니다.
4. 새 약은 오른쪽 아래 **약 추가**로 넣습니다.

## 주의

이 앱은 약을 기록해 두는 용도이며 복용 판단을 대신하지 않습니다. 복용 전 약사·의사와 상담하고, 유통기한이 지난 약은 약국이나 보건소의 폐의약품 수거함을 이용하세요. 성분이 겹치는 약(예: 해열진통제와 종합감기약)은 함께 먹기 전에 성분표를 확인하세요.

## 개발

- 단일 HTML 파일, 빌드 도구 없음.
- 저장 키: `med_item_<id>`, `med_custom_ids` (localStorage)

## 릴리즈

`VERSION` 파일 값을 올려 `main`에 푸시하면 GitHub Actions가 태그(`v<VERSION>`)와 릴리즈를 자동 생성합니다.

```bash
echo "1.0.1" > VERSION
git commit -am "chore: bump version to 1.0.1"
git push origin main
```

- 태그 직접 푸시: `git tag v1.0.1 && git push origin v1.0.1`
- 수동 실행: Actions → Release → Run workflow
- 릴리즈 자산: `index.html`, `home-medicine-box-v<버전>.zip`(배포용), `home-medicine-box-v<버전>.html`

워크플로우: [`.github/workflows/release.yml`](.github/workflows/release.yml)

## 라이선스

MIT
