API 문서는 [Swagger](https://ribuddy.kyeoungwoon.kr/docs) 에서 확인 가능합니다.

---

## 기본 형식 (JSON)

```json
{
  "isSuccess": true,
  "code":"COMMON200",
  "message": "요청이 성공했습니다.",
  "result": "Hello World!",
  "error": null
}
```

### 필드 설명

`isSuccess` (boolean) : API 요청의 성공 유무를 나타냅니다, 기본적으로 서버 내부에서 에러가 발생하지 않고 처리되었을 경우 `true`를 반환합니다.  
`code` (string) : HTTP Status Code와 별개로, Application 단에서 자체적으로 정한 코드를 반환합니다. 코드 목록은 [이 글 - WIP]() 을 참고해주세요.  
`message` (string) : 요청 처리 결과에 대한 간단한 요약을 제공합니다. 자세한 사항은 `result` 필드를 확인하세요.  
`error` (JSON object) : 요청에서 에러가 발생했을 경우 사유 등 ErrorPayload가 담겨 있습니다. 객체 내부 형식은 변경 가능성이 있습니다.  

---

### Server ApiCommonResponse Class Code (참고용)

```ts
export class ErrorPayload {
  data: any;
}

export class ApiCommonResponse<T = any> {
  isSuccess: boolean;
  code: string;
  message: string;
  result: T | null;
  error: ErrorPayload | null;

  private constructor(
    isSuccess: boolean,
    code: string,
    message: string,
    result: T | null,
    error: ErrorPayload | null,
  ) {
    this.isSuccess = isSuccess; // 요청 성공 여부를 boolean으로 표현
    this.code = code; // HTTP 상태코드가 아닌, 서비스 자체의 응답코드임
    this.message = message; // 요청 결과에 대한 간단한 설명
    this.result = result; // 응답 데이터
    this.error = error; // 에러 정보
  }

  /**
   * API 요청 성공 응답을 생성합니다.
   * @param successCode - 어플리케이션 자체 응답 코드 (string)
   * @param message - 요청 응답에 관한 간단한 메세지 (e.g. "게시글이 정상적으로 생성되었습니다.")
   * @param result - 응답 데이터 (필요 시)
   */
  static success<T>(successCode: string, message: string, result: T): ApiCommonResponse<T> {
    return new ApiCommonResponse(true, successCode, message, result, null);
  }

  /**
   * API 요청 실패 응답을 생성합니다.
   * @param errorCode - 어플리케이션 자체 에러 코드 (string)
   * @param reason - 요청 실패에 대한 간단한 설명 (e.g. "존재하지 않는 게시글입니다.")
   * @param data - 추가적인 에러 정보 (필요 시)
   */
  static fail(errorCode: string, reason: string, data: any): ApiCommonResponse<null> {
    return new ApiCommonResponse(false, errorCode, reason, null, data ?? null);
  }
}
```