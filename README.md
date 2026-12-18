# 📊 Claude Code Hook: exp-log

> YOLO 학습이 끝나면 **best epoch와 정확도를 README 비교표에 자동으로 기록**하는 Hook

**Hook(훅)** 은 Claude Code가 정해진 시점에 자동으로 실행하는 명령이다. `exp-log`는 Claude Code를 시작할 때와 응답이 끝날 때 `runs/` 폴더를 검사하므로, 터미널에서 직접 학습한 결과도 기록된다.

**주요 기능**

- 분류(top1 정확도)와 탐지(mAP50-95)의 best epoch 자동 선택
- 기준 실험과 달라진 설정 표시 (예: batch 32→16)
- 과적합 경고와 최고 기록 굵게 표시
- 직접 적은 test 정확도와 메모 보존

**안전장치**

- `README.md`에 `exp-log` 표식을 넣은 프로젝트에서만 동작
- 표식 안쪽만 수정하고, 학습이 끝난 실험만 기록

## 1. 설치

Claude Code에 한 줄씩 입력한 뒤, Claude Code를 새로 연다.

1. `/plugin marketplace add SilverStarGo/exp-log-hook`
2. `/plugin install exp-log@exp-log-marketplace`

## 2. 사용 예시

1. 프로젝트의 `README.md`에 `<!-- exp-log:start -->`와 `<!-- exp-log:end -->`를 한 줄씩 넣는다.
2. 평소처럼 학습한다. 예: `model.train(data="dataset", epochs=30, batch=32, name="exp1")`
3. 같은 폴더에서 `claude`를 실행하면 `exp-log: README 실험 표를 갱신했습니다 (새 실험 2개)` 알림이 뜨고 표가 생긴다.

아래는 결과 예시다(설명용 값).

| 실험 | 바꾼 것 | 모델 | epochs | batch | best epoch | val top1 | 학습 시간 | 경고 | test | 메모 |
|---|---|---|---|---|---|---|---|---|---|---|
| exp1 | 기준 | yolo11n-cls.pt | 30 | 32 | 19 | 91.0% | 116초 |  |  |  |
| **exp2** | batch 32→16 | yolo11n-cls.pt | 30 | 16 | 21 | **95.0%** | 120초 |  |  |  |

## 3. 표의 열

| 열 | 내용 |
|---|---|
| 바꾼 것 | 이름이 같은 묶음의 첫 번호(예: `exp1`)와 달라진 설정 |
| best epoch | 분류는 top1 정확도, 탐지는 mAP50-95가 가장 높은 epoch |
| val top1 / val mAP50-95 | best epoch의 검증 지표. 표에서 가장 높은 값은 굵게 표시 |
| 경고 | 마지막 val loss가 최저값의 1.2배 이상이면 `⚠️ 과적합` |
| test, 메모 | **직접 적는 칸.** 갱신해도 지워지지 않는다 |

표식 안의 다른 칸과 문장은 갱신할 때 다시 만들어진다. 따로 적을 글은 표식 밖에 쓴다.

## 4. 한계

- `plots=False`로 학습하면 `results.png`가 없어 기록되지 않는다.
- `python` 명령이 실행되는 환경이 필요하다. 추가 라이브러리는 필요 없다.
- Claude Code를 실행한 폴더의 `README.md`와 `runs/`만 본다.

## 5. 시험

`python -m unittest discover -s tests`
