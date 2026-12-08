# 우리집 약장 (Home Medicine Box)

집에 있는 상비약·영양제 재고와 유통기한을 기록하고, **이번에 살 것**을 정리하는 단일 파일 웹앱입니다.

- 공개 페이지: https://codex-devlab.github.io/home-medicine-box/
- 외부 CDN·라이브러리 없음. `index.html` 파일 하나로 동작합니다.
- 기록은 브라우저 `localStorage`에만 저장됩니다. 서버·계정·전송 없음. 다만 블로그에 올라간 공개 페이지에는 Google AdSense 광고와 Google Analytics 방문 통계 스크립트가 포함되며, 입력한 약 기록은 그 스크립트로 보내지 않습니다.
- 처음 열면 일반 가정용 기본 세트 6종(해열진통제, 종합감기약, 소화제, 상처 연고, 지사제, 비타민D)이 들어 있습니다. 필요 없으면 삭제하거나 수정하세요.

## 기능

- 품목별 이름·성분·용도·규격, 복용자, 메모
- 유통기한 D-day 표시 (30일 이내 강조, 지난 것은 만료)
- 재고 상태(여유 / 거의 다 씀 / 없음)
- **이번에 살 것** 체크 → 구매 목록으로 모아 **클립보드 복사**
- 검색(이름·성분·용도), 분류·구매·보유 필터
- 품목 추가·수정·삭제
- 백업 파일 저장 / 불러오기 (아래 ‘백업과 복원’)

## 쓰는 법

1. `index.html`을 브라우저로 엽니다. (또는 정적 호스팅에 올립니다)
2. 카드를 눌러 유통기한·복용자·메모를 채웁니다. 입력하면 바로 저장됩니다.
3. 다 쓴 약은 ‘이번에 살 것’을 눌러 구매 목록에 담고, 아래 버튼으로 목록을 복사합니다.
4. 새 약은 오른쪽 아래 **약 추가**로 넣습니다.
5. 기록이 쌓이면 **백업 · 복원**에서 백업 파일을 저장해 두세요.

## 백업과 복원

기록은 브라우저에만 있어 기기를 바꾸거나 브라우저 데이터를 지우면 사라집니다. 아이폰 사파리는 홈 화면에 추가하지 않은 사이트의 데이터를 오래 방문하지 않으면(약 7일) 지울 수 있습니다.

- **백업 파일 저장**: `home-medicine-box-backup-YYYYMMDD.json` 다운로드. 다운로드가 막히는 앱 내 브라우저용으로 **백업 내용 복사**(클립보드)도 있습니다.
- **백업 불러오기**: JSON 파일 선택 또는 복사한 내용을 붙여 넣기. `app`·`format`·`data` 형식과 키(`med_` 시작)를 검사하고, 현재 기록이 **교체**된다는 확인창(현재 개수 vs 백업 개수)을 거칩니다. 형식이 틀리면 오류를 보여 주고 아무것도 바꾸지 않습니다.
- 마지막 백업 후 7일이 지났고 저장된 기록이 있으면 한 줄 안내가 나타납니다.

백업 형식(`format: 1`):

```json
{
  "app": "home-medicine-box",
  "format": 1,
  "exportedAt": "2026-12-08T03:00:00.000Z",
  "data": { "med_item_b1": "{...}", "med_custom_ids": "[...]" }
}
```

`data`는 localStorage의 `med_*` 키와 원본 문자열 값 그대로입니다. 저장소 점검용 `med_probe`와 마지막 백업 시각 `med_last_backup_at`은 포함하지 않습니다(복원해도 백업 시각은 바뀌지 않음).

## 주의

이 앱은 약을 기록해 두는 용도이며 복용 판단을 대신하지 않습니다. 복용 전 약사·의사와 상담하고, 유통기한이 지난 약은 약국이나 보건소의 폐의약품 수거함을 이용하세요. 성분이 겹치는 약(예: 해열진통제와 종합감기약)은 함께 먹기 전에 성분표를 확인하세요.

## 개발

- 단일 HTML 파일, 빌드 도구 없음.
- 저장 키(localStorage): `med_item_<id>`, `med_custom_ids`, `med_last_backup_at`(백업 시각), `med_probe`(저장소 점검용, 즉시 삭제)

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
