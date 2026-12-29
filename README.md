# 예약 노트

클라우드 예약이 생성한 Markdown을 보관하고, 개인 PC에서 Obsidian Vault로 가져오기 위한 저장소입니다.

## 파일 구조

```text
notes/
  japanese-reading/
    YYYY/
      MM/
        YYYY-MM-DD/
          <slug>.md
```

날짜 경로는 한국 시간(Asia/Seoul) 기준의 예약 실행일을 사용합니다. 파일명에는 실행을 재시도해도 같은 글을 식별할 수 있도록 고정된 슬러그를 씁니다.

Markdown 파일에는 아래와 같이 기록 날짜, 제목, 슬러그, 원문 주소를 담습니다. 아래 값은 형식 예시입니다.

```yaml
---
date: 2026-12-29
title: "일본어 기사 독해"
slug: 2026-12-29-morning-it
source: "https://example.com/article"
---
```

## 작업 흐름

1. 예약이 실행 결과를 Markdown으로 만들어 이 저장소에 커밋합니다.
2. PC에서 저장소를 갱신한 뒤 새 글을 Vault의 `30. Japanese/Reading/YYYY/MM/YYYY-MM-DD/`로 가져옵니다. 같은 슬러그나 원문 주소가 이미 있으면 기존 노트를 유지합니다.
3. 블로그에 공개할 글은 Vault에서 선별하고 별도의 게시 과정으로 D1에 업로드합니다.

초기 상태에서는 저장소 구조만 준비되어 있습니다. GitHub 원격 연결, 예약 커밋, Vault 가져오기 자동화는 별도로 설정합니다.
