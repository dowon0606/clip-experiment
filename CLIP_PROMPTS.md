# CLIP 실행 프롬프트 및 작업 로그

**작성일:** 2026-05-20  
**도구:** Codex  
**대상:** OpenAI CLIP 공식 구현 및 Interacting with CLIP Colab 예제  
**환경:** Windows, Python 3.11, CPU 실행

---

## 1. 저장소 준비

### 사용자 요청

```text
[openai/CLIP](https://github.com/openai/CLIP) 이거 직접 실행해주고 결과 보여줄래?
```

### 수행 내용

- 작업 폴더가 비어 있음을 확인했다.
- `git`이 PATH에 없어 `git clone`은 사용할 수 없었다.
- GitHub ZIP archive를 다운로드하고 압축 해제했다.
- `CLIP-main` 폴더에서 README와 `setup.py`를 확인했다.

---

## 2. Python 및 의존성 구성

### 발견한 문제

- `python` 명령이 Microsoft Store alias만 가리키고 실제 Python 인터프리터가 없었다.
- `py`, `conda`, `mamba`, `uv`, `pip`도 PATH에 없었다.

### 수행 내용

- `winget`으로 Python 3.11을 설치했다.
- 설치된 Python 경로를 직접 확인했다.

```text
C:\Users\이병량1\AppData\Local\Programs\Python\Python311\python.exe
```

- 프로젝트 내부에 `.venv` 가상환경을 만들었다.
- `torch`, `torchvision`, `ftfy`, `regex`, `tqdm`을 설치했다.
- 기본 PyTorch wheel에서 DLL 오류가 발생하여 CPU 전용 wheel로 재설치했다.
- `numpy==1.26.4`로 낮춰 PyTorch 2.3.1과 호환되도록 조정했다.

---

## 3. README 기본 예제 실행

### 생성 파일

```text
run_clip_example.py
```

### 실행 결과

```text
device: cpu
a diagram: 0.992794
a dog: 0.004211
a cat: 0.002996
prediction: a diagram
```

---

## 4. Colab 예제 변환 실행

### 사용자 요청

```text
이거 코드 환경에 맞게 실행해줄래?
https://colab.research.google.com/github/openai/clip/blob/master/notebooks/Interacting_with_CLIP.ipynb
```

### 수행 내용

- repo 안에 포함된 `notebooks/Interacting_with_CLIP.ipynb`를 확인했다.
- Colab의 `.cuda()` 호출을 `device` 기반 코드로 변경했다.
- `%matplotlib inline` 같은 notebook magic을 제거했다.
- 그래프를 화면 출력 대신 PNG로 저장하도록 바꿨다.
- `scikit-image`, `matplotlib`을 설치했다.

### 생성 파일

```text
run_interacting_with_clip.py
outputs/skimage_samples.png
outputs/text_image_similarity.png
outputs/cifar_zero_shot_predictions.png
```

### 주요 실행 결과

```text
Torch version: 2.3.1+cpu
Device: cpu
Model parameters: 151,277,313
Input resolution: 224
Context length: 77
Vocab size: 49408
```

---

## 5. 결과 파일 복사

### 사용자 요청

```text
저 스크립트와 그림들 I:\[00] 성균관대학교\open 여기에 다운 받아줄래?
```

### 수행 내용

다음 파일을 `I:\[00] 성균관대학교\open`에 복사했다.

```text
run_interacting_with_clip.py
skimage_samples.png
text_image_similarity.png
cifar_zero_shot_predictions.png
```

---

## 6. 최종 결과 해석

- README 예제에서는 `CLIP.png`를 `a diagram`으로 0.992794 확률로 예측했다.
- skimage 샘플 8개에서는 모든 이미지가 자기 설명 텍스트와 가장 높은 similarity를 보였다.
- CIFAR-100 zero-shot에서는 `motorcycle`, `rocket`, `cup`처럼 후보 클래스와 이미지가 잘 맞는 경우 높은 확률을 보였다.
- `astronaut`, `tabby cat`, `page of text`처럼 CIFAR-100 클래스에 직접 대응이 부족한 경우에는 부정확한 결과도 나타났다.

---

## 7. 생성 산출물

```text
CLIP_PROMPTS.md
CLIP_Report.md
CLIP_Report.docx
skimage_samples.png
text_image_similarity.png
cifar_zero_shot_predictions.png
```
