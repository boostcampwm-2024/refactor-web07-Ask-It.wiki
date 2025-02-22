## 📄 사용자 경험 개선을 위한 LLM 응답 스트리밍 도입

클라우드 서비스에서 제공하는 LLM 모델 기반 기능, 질문 개선하기 / 답변 개선하기 에서 전체 응답이 생성되어 클라이언트로 전달될 때까지 사용자가 기다려야 하는 지연 문제를 개선하기 위해, 스트리밍 데이터를 활용하여 초기 화면을 빠르게 렌더링하는 방식으로 전환하였습니다. 이 변경을 통해 초기 로딩 시간을 단축하고 사용자 경험을 크게 향상시켰습니다.

## 🧩 **배경 및 필요성**

Ask-It 프로젝트에서는 질문 개선하기와 답변 개선하기 기능을 제공합니다. 이 기능들은 클로바 스튜디오의 하이퍼 클로바 모델을 이용하고 있고, LLM 모델이 모든 응답을 완전히 생성한 후 클라이언트로 전송하는 방식이여서, 전체 응답이 도착하기까지 긴 지연 시간이 발생하였습니다.

이런 문제로 질문 및 답변 개선 기능을 제공하는 서비스 내에서, 사용자 경험 개선이 중요한 과제로 대두되었습니다.

따라서 사용자가 응답을 받기 시작하는 첫 화면의 렌더링 시간을 줄여, 대기 시간 동안의 사용자가 불편함을 최소화하고 즉각적인 피드백을 제공하고자 하였습니다.

## 🔍 **기술적 분석 및 비교**

기존 방식과 스트리밍 방식을 비교했습니다.

### 기존 방식

- 전체 응답 수신 후 렌더링을 진행함
- 장점: 응답 데이터의 완전성을 보장할 수 있음
- 단점: 전체 응답을 기다려야 하므로 초기 화면 로딩 시간이 길어짐

### 스트리밍 방식

- 데이터를 실시간으로 전달
- 장점: 응답의 일부라도 빠르게 사용자에게 보여줌으로써 초기 화면 로딩 시간을 대폭 단축
- 단점: 데이터의 순서나 완전성을 관리하는 추가 로직이 필요함

스트리밍 방식이 사용자 경험 개선에 집중하여 초기 피드백 시간을 최소화하는 것이 중요하였고, 전체 응답 처리 시간과 비교할 때 사용자에게 첫 화면을 빠르게 제공하는 점이 큰 장점으로 작용하였습니다.

## 🗺️ 문제 해결 과정

서버에서 스트리밍 방식으로 전달하는 데이터를 실시간으로 받아, 각 데이터 조각을 파싱하고 합치는 로직을 추가하였습니다.

```tsx
export const postQuestionImprovementStream = async (
  body: QuestionImprovementRequest,
  onMessage: (message: { type: string; content: string }) => void,
  onComplete?: () => void,
  onError?: (error: unknown) => void,
) => {
  const response = await fetch('/api/ai/question-improve', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(QuestionImprovementRequestSchema.parse(body)),
  });

  if (response.status === 403) {
    if (onError) onError(new Error('Forbidden'));
    return;
  }

  if (!response.body) throw new Error('ReadableStream not supported');

  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  const processLine = (line: string): void => {
    if (!line.trim()) return;
    try {
      const parsed = JSON.parse(line);
      if (parsed.type === 'stream') {
        onMessage(parsed);
      }
    } catch (error) {
      if (onError) onError(error);
    }
  };

  try {
    let result = await reader.read();
    while (!result.done) {
      buffer += decoder.decode(result.value, { stream: true });
      const lines = buffer.split('\n');
      buffer = lines.pop() || '';
      for (const line of lines) {
        processLine(line);
      }
      result = await reader.read();
    }
    if (onComplete) onComplete();
  } catch (error) {
    if (onError) onError(error);
  }
};
```

이후, 파싱된 데이터에 따라 자연스럽게 스트리밍 데이터가 표현될 수 있도록 전용 컴포넌트를 구현하여, 사용자가 실시간으로 데이터를 확인할 수 있게 하였습니다.

스트리밍 데이터를 수신하는 동안 애니메이션 진행과 함께, 중복 요청이 발생하지 않도록 방지하고, 클라이언트 측에서 발생할 수 있는 예외 상황에 대한 처리를 추가하였습니다.

## 📈 **결과 및 성과**

- 초기 화면 렌더링 시간이 크게 단축되어 사용자 만족도 향상