# 🧮 AIab — AI 수학 학습 도우미

**문제를 찍어 올리면 AI가 단계별 풀이를 보여주는 수학 학습 앱**

<br>

## 📌 소개

수학 문제를 풀다 막혔을 때 답만 보는 것으로는 실력이 늘지 않습니다.
AIab은 문제 사진을 올리면 AI가 풀이 과정을 단계별로 설명하고, 학년에 맞는 연습 문제와 AI 시험지를 만들어 주어 스스로 이해하며 공부할 수 있게 돕습니다.

<br>

## ✨ 주요 기능

| 기능 | 설명 |
| --- | --- |
| 이미지 문제 풀이 | 문제 사진을 올리면 GPT가 단계별 풀이를 생성 |
| 유사 문제 검색 | 템플릿 매칭으로 비슷한 유형의 문제를 찾아 줌 |
| 그래프 변환 | 함수식을 그래프로 그려 보여 줌 |
| 학년별 맞춤 퀴즈 | 학년 범위에 맞춘 GPT 퀴즈 · 결과 · 오답 복습 |
| AI 시험지 생성 | 원하는 범위로 시험지를 만들어 풀어 보기 |
| 오답 노트 · 기록 | 풀이 기록, 검색 기록, 퀴즈 기록 저장 |

<br>

## 🛠 기술 스택

| 영역 | 기술 |
| --- | --- |
| 앱 | Flutter (Dart) |
| 백엔드 | FastAPI (Python) |
| AI | OpenAI GPT API · 템플릿 매칭 · matplotlib |

<br>

## 📁 폴더 구조

```
AIab/
├── frontend/   # Flutter 앱 (lib/screens: 화면)
├── backend/    # FastAPI 서버 (main.py), 문제 · 사용자 · 기록 데이터
└── AI/         # GPT 풀이 처리, 템플릿 매칭
```

<br>

## ▶️ 실행

```bash
# 백엔드 (프로젝트 루트에서)
pip install fastapi uvicorn openai python-dotenv matplotlib numpy requests
export OPENAI_API_KEY=...
uvicorn backend.main:app --reload

# 앱
cd frontend
flutter pub get
flutter run
```
