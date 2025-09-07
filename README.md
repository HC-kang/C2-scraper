# Korean Research Institute Web Scraper

한국 주요 연구기관들의 연구자료를 자동으로 수집하는 스크레이퍼

## 지원 기관

- IFANS (국립외교원 외교안보연구소)
- KIDA (한국국방연구원)
- INSS (국가안보전략연구원)
- EAI (동아시아연구원)
- KINU (통일연구원)
- DBPIA (학술 데이터베이스)

## 설치

```bash
npm install
npm run build
```

## 사용법

### 모든 스크레이퍼 실행
```bash
npm run start run
```

### 특정 스크레이퍼만 실행
```bash
npm run start run KIDA
npm run start run IFANS
```

### 스케줄링
```bash
# 매일 오전 9시 실행
npm run start schedule

# 매시간 실행
npm run start schedule hourly
```

### 통계 확인
```bash
npm run start stats
```

## 데이터 저장

- SQLite 데이터베이스: `./data/articles.db`
- 텍스트 파일: `./data/files/[기관명]/`