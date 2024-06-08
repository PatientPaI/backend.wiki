## 📝 코드 스타일 적용하기
1. `Settings(Ctrl+Alt+S)`에서 `Editor > Code Style`에 들어갑니다.
2. `Import Scheme > IntelliJ IDEA code style XML`에서 [custom-google-style-4space-indent.xml](https://github.com/goaheadgogo/backend/blob/main/styleguide/intellij-java-google-style-4-space-indent.xml)을 적용시킵니다.

![image](https://github.com/goaheadgogo/backend/assets/8318212/e39a4d70-0908-4135-a012-dae80bc10373)

## 🔄 자동으로 import 정리하기
1. `Settings(Ctrl+Alt+S)`에서 `Editor > General > Auto Import`를 들어갑니다.
2. `Add unambiguous imports on the fly`와 `Optimize imports on the fly`를 체크합니다.
    - `Add unambiguous imports on the fly`: 입력한 클래스명이 여러 패키지에서 중복되지 않고 유일한 경우에 자동으로 import문을 추가합니다.
    - `Optimize imports on the fly`: 코드 작성 중에 불필요한 import 문을 자동으로 제거하고, import 순서를 정리해주는 기능입니다. (Ctrl+Alt+O로도 가능)

![image](https://github.com/goaheadgogo/backend/assets/8318212/d7979e83-944e-4e2d-a1fb-2eeb9a509bca)

## 📂 저장 시 파일 끝에 개행 자동으로 추가하기
1. `Settings(Ctrl+Alt+S)`에서 `Editor > General`를 들어갑니다.
2. `Ensure every saved file ends with a line break`를 체크합니다.

![image](https://github.com/goaheadgogo/backend/assets/8318212/05388591-9057-4986-a536-286fa3bc7fae)