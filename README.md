# TurtleMacro (`TurtleMacro.exe`)

**Conditional screen-region macro for Windows** that triggers actions **only when specific text or phrases appear inside a designated screen area**.

Unlike traditional time-delay or blind-click macros that keep running regardless of screen state, **TurtleMacro** watches a specific Region of Interest (ROI) and executes your macro **only after the target text condition is met**.

![TurtleMacro Region & Text Trigger Preview](./screenshots/turtlemacro-roi.png)
> *Replace `./screenshots/turtlemacro-roi.png` with your actual `TurtleMacro.exe` capture showing the selected screen region, target text rule, and macro actions.*

---

## Why TurtleMacro Instead of a Standard Macro?

| Feature | Standard Macros | **TurtleMacro (`TurtleMacro.exe`)** |
| :--- | :--- | :--- |
| **Execution Timing** | Fixed timers / loops / manual hotkeys | **Conditional — runs only when target text appears in a set area** |
| **Screen Scope** | Full screen or blind coordinates | **Focused Region of Interest (ROI)** for lower overhead and fewer false triggers |
| **Error Risk** | Higher risk of clicking wrong spots when UI changes | **Safer** because actions wait for expected on-screen text first |

---

## Key Features

* **Region-Specific Text Trigger (Core Feature):** Select a target area on screen and define trigger phrases/text. Actions run **only when matching text appears in that exact region**.
* **Targeted Area Monitoring:** Watch only the necessary screen zone rather than scanning the entire desktop continuously.
* **Custom Action Sequences:** Run mouse clicks, keystrokes, or shortcuts once the text condition matches, with optional cooldowns to prevent duplicate firing.
* **Standalone Windows Executable (`TurtleMacro.exe`):** Ready to run on Windows without complex environment setup.

---

## Quick Start

1. Download the latest `TurtleMacro.exe`.
2. Launch `TurtleMacro.exe`.
3. Select the **target screen region** where the trigger text will appear.
4. Enter the **target phrase/text** to watch for and configure the **action** to execute when detected.
5. Start monitoring and press your emergency stop hotkey whenever needed to pause or halt immediately.

---

## GitHub Topics

`windows` `macro` `automation` `ocr` `screen-capture` `region-detection` `desktop-app` `utility`

---

## 🇰🇷 한국어 안내 (Korean)

### TurtleMacro (`TurtleMacro.exe`) 소개

**TurtleMacro**는 화면의 **특정 영역을 지정한 뒤, 해당 영역에 원하는 문구가 떴을 때만** 매크로를 동작시키는 Windows용 조건부 매크로 프로그램입니다.

정해진 시간 간격이나 단순 반복만으로 움직이는 일반 매크로와 달리, **화면 속 특정 문구 등장 여부**를 조건으로 삼기 때문에 불필요한 실행이나 엉뚱한 위치 클릭을 줄일 수 있습니다.

![TurtleMacro 영역 지정 및 문구 감지 캡처](./screenshots/turtlemacro-roi.png)

### 일반 매크로와의 차이점

* **조건부 실행:** 문구가 감지되지 않으면 대기하고, 지정한 영역에 문구가 나타날 때만 다음 동작을 수행합니다.
* **영역 지정(ROI) 감시:** 화면 전체가 아닌 필요한 구역만 감시하도록 설정해 불필요한 간섭과 오작동 가능성을 낮춥니다.
* **실행 안정성:** 화면 상태가 바뀔 때까지 기다린 뒤 동작하므로 단순 타이머 기반 매크로보다 예측 가능성이 높습니다.

### 주요 기능

* **특정 영역 문구 감지 실행:** 지정한 좌표/영역 내에 설정한 문구가 표시될 때만 매크로 동작 실행
* **쿨다운 및 안전 제어:** 연속 중복 실행 방지 설정 및 즉시 중지 단축키 지원
* **단일 실행 파일 배포:** `TurtleMacro.exe` 형태로 간편하게 배포 및 실행

### 사용 방법

1. `TurtleMacro.exe`를 다운로드합니다.
2. `TurtleMacro.exe`를 실행한 뒤 **감시할 화면 영역**을 지정합니다.
3. **감지할 문구**와 문구가 떴을 때 수행할 **매크로 동작**을 설정합니다.
4. 감시를 시작하고, 필요할 때 중지 단축키로 즉시 멈출 수 있습니다.
