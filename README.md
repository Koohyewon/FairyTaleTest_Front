# 신데렐라 MBTI 테스트

> 성결대학교 동아리 페스티벌에서 실제 운영한 성격 테스트 웹 서비스

---

## 프로젝트 개요

성결대학교 멋쟁이사자처럼 13기 운영진이 동아리 페스티벌 부스를 위해 제작한 MBTI 스타일의 성격 테스트입니다. 신데렐라 동화 속 상황을 12개의 이지선다 질문으로 재구성해, 사용자가 자신의 MBTI 유형을 재미있게 확인할 수 있도록 했습니다. 페스티벌 당일 성결대 학생들이 직접 접속해 테스트를 완료하고, 결과 화면을 부스에 제시하면 이벤트 경품을 받는 방식으로 운영되었습니다.

**팀 구성:** 프론트엔드 2명, 백엔드 2명, UX/UI 기획·디자인 1명 (총 5명)

---

## 기술 스택

| 분류 | 사용 기술 |
|------|-----------|
| 프레임워크 | React 19, Vite 7 |
| 스타일링 | Tailwind CSS v4 |
| 라우팅 | React Router v7 |
| HTTP 통신 | Axios |
| 기타 | Lottie React (로딩 애니메이션), Lucide React, React Icons |

---

## 내가 담당한 부분: 이지선다 테스트 화면

`CinderellaMBTITest.jsx`가 내가 직접 구현한 파일입니다.

### 질문 데이터 구조

12개의 질문을 컴포넌트 내 배열로 관리했습니다. 각 항목은 신데렐라 스토리의 장면(`scene`), 상황 설명(`description`), 질문 텍스트(`question`), 그리고 두 개의 선택지로 구성됩니다. 선택지에는 MBTI 축에 해당하는 `value`(E/I, S/N, T/F, J/P 중 하나)가 매핑되어 있습니다.

질문 배분은 다음과 같습니다.

- Q1, Q5, Q9 → E / I 축
- Q2, Q6, Q10 → S / N 축
- Q3, Q7, Q12 → J / P 축
- Q4, Q8, Q11 → T / F 축

### 선택 처리 흐름

사용자가 선택지를 클릭하면 `handleAnswer`가 `{ questionId, answer }` 객체를 `answers` 배열에 추가하고 다음 질문으로 넘어갑니다. 12번째 질문을 완료하면 답변 배열 전체를 `state`에 실어 로딩 페이지로 이동합니다.

```js
// 핵심 흐름 (CinderellaMBTITest.jsx:170-181)
const handleAnswer = (answer) => {
  const newAnswer = { questionId: currentStep, answer };
  const updatedAnswers = [...answers, newAnswer];
  setAnswers(updatedAnswers);

  if (currentStep < 12) {
    setCurrentStep(currentStep + 1);
  } else {
    navigate("/loading", { state: { answers: updatedAnswers } });
  }
};
```

뒤로가기(`goBack`)는 마지막 답변을 배열에서 제거하고 한 단계 되돌립니다.

### 결과 산출 방식

프론트는 답변 배열을 그대로 백엔드(`https://calc.sku-sku.com/mbti/result`)에 POST하고, 서버에서 MBTI 타입 문자열을 반환합니다. 결과값은 URL-safe Base64로 인코딩되어 `/result?data=...` 형태로 전달되며, 결과 페이지에서 디코딩 후 16개 MBTI 유형 이미지 중 하나를 표시합니다.

---

## 배운 점

짧은 기간에 실제로 배포해 행사에서 쓰이는 서비스를 처음 만들어봤습니다. "동작은 하는데 배포는 나중에"가 아니라, 당일 학생들이 실제로 접속하는 상황이었기 때문에 엣지 케이스(뒤로가기 시 답변 복구, 카카오 인앱 브라우저에서의 이미지 저장 처리 등)를 더 신경 쓰게 되었습니다. 소규모 팀 프로젝트에서 프론트-백 간 데이터 구조를 맞추는 과정이 실질적인 협업 경험이 되었습니다.
