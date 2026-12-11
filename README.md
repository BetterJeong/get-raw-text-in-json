# JSON에서 raw text 가져오기

폴더 안의 JSON 파일마다 `page_data` 배열의 `raw_text` 값을 모아, 같은 이름의 `.txt` 파일로 저장하는 코드입니다.

- 기간: 2023.09
- 기술: Python (표준 라이브러리 `json`, `os`)

## 구성

| 경로 | 내용 |
| --- | --- |
| `json_parsing.py` | `extract_raw_text_from_json()`: JSON 한 개에서 `raw_text` 목록 추출<br>`process_all_json_files_in_directory()`: 폴더의 모든 `.json`을 처리해 `<파일 이름>.txt`로 저장 |

코드가 읽는 JSON 형식

```json
{
  "page_data": [
    { "raw_text": "..." },
    { "raw_text": "..." }
  ]
}
```

결과 텍스트 파일에는 `raw_text` 값마다 끝에 줄바꿈을 붙여 차례로 씁니다.

## 실행 방법

```
python json_parsing.py
```

- 따로 설치할 패키지는 없습니다.
- 실행한 폴더(`.`)의 `.json` 파일을 읽어 `text_files/` 폴더에 저장합니다. 폴더가 없으면 만듭니다.
- 경로는 파일 아래쪽 `input_directory`, `output_directory`에서 바꿉니다.
