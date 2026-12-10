# 한국어 혐오·욕설 탐지와 순화 (KcBERT 파인튜닝 + GPT)

입력한 문장이 혐오·욕설인지 KcBERT로 판별하고, 혐오·욕설이면 GPT로 예의 바른 문장으로 바꿔 주는 시스템입니다.
한성대학교 자연어처리 기말 프로젝트(2025년 1학기)입니다.

## 파이프라인
```
AI Hub 대화 JSON ─▶ 1_json_csv ─▶ 2_split_data ─▶ 3_train_bert ─▶ 4_inference
                   문장·라벨 추출    학습/검증 분할    KcBERT 파인튜닝   우회 욕설 정규화 → 분류 → GPT 순화
```

| 단계 | 파일 | 내용 |
|---|---|---|
| 1 | [`1_json_csv.ipynb`](finalProject/1_json_csv.ipynb) | AI Hub 대화 데이터에서 문장과 비윤리 여부(`is_immoral`)를 뽑아 CSV로 저장, 중복 제거 → 69,356문장 (혐오 39,854 / 정상 29,502) |
| 2 | [`2_split_data.ipynb`](finalProject/2_split_data.ipynb) | 라벨 비율을 유지해 학습 55,484 / 검증 13,872로 분할 |
| 3 | [`3_train_bert.ipynb`](finalProject/3_train_bert.ipynb) | `beomi/kcbert-base`를 2-클래스 분류로 파인튜닝 (max_length 64, batch 32, 1 epoch) |
| 4 | [`4_inference_py.py`](finalProject/4_inference_py.py) | 실시간 입력 → 정규화 → 분류 → 혐오면 GPT로 순화 |

## 특징
- **우회 욕설 정규화**: `ㅅㅂ`, `씨1발`, `c1bal`, `씨**발`처럼 숫자·기호·자모로 바꾼 표현을 정규식으로 표준형으로 되돌린 뒤 분류합니다. 모델이 학습 때 보지 못한 변형에도 대응하기 위해서입니다.
- **탐지 후 순화**: 단순히 막는 대신, 혐오·욕설로 판정된 문장만 GPT-3.5에 보내 의미는 살리고 표현만 순화합니다.

## 결과
1 epoch 학습 후 학습 손실 0.391, 검증 손실 0.343입니다.

## 실행 방법
Google Colab 기준으로 작성했습니다. 1~3단계는 Colab 노트북(`.ipynb`), 4단계는 파이썬 파일이며, 모두 Google Drive의 `finalProject` 폴더에서 실행합니다.
- **데이터 준비**: AI Hub에서 텍스트 윤리검증 데이터를 받아 대화 파일 `talksets-train-1_aihub.json` ~ `talksets-train-5_aihub.json`을 `1_json_csv.ipynb`와 같은 폴더에 둡니다.
  1단계를 실행하면 `hate_speech_dataset.csv`가 만들어지고, 2단계가 이를 `data/train.csv`, `data/val.csv`로 나눕니다.
- 1~3단계를 차례로 실행하면 `finalProject/finetuned_bert/`에 모델이 저장되고, 4단계가 이 폴더에서 모델을 불러옵니다.
- 4단계를 실행하려면 `refine_with_gpt()` 안의 `openai.api_key`에 자신의 키를 넣어야 합니다.

## 포함하지 않은 것
- 학습된 모델 가중치(약 440MB)는 용량 때문에 올리지 않았습니다. [`finalProject/finetuned_bert/`](finalProject/finetuned_bert)에는 모델 설정(`config.json`), 토크나이저 파일, 학습 설정(`training_args.bin`)만 있습니다.
- AI Hub 데이터는 재배포할 수 없어서 원본 JSON과 가공한 CSV 모두 올리지 않았습니다. 위의 데이터 준비 방법대로 직접 받아서 만들 수 있습니다.
