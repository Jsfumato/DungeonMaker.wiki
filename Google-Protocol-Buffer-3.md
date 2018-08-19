다음의 내용은 [google protocol buffer 공식페이지](https://developers.google.com/protocol-buffers/docs/proto3) 내용을 번역한 것입니다.

# Overview
프로토콜 버퍼 개발문서입니다. 프로토콜 버퍼는 언어 중립적, 플랫폼 중립적이며 직렬화된 데이터를 의사소통 프로토콜이나 데이터 저장 등의 용도로 확장 가능한 도구입니다.

이 문서는 프로토콜 버퍼를 자신의 애플리케이션에 적용하고자 하는 자바, C++, 또는 파이썬 개발자들을 위한 개발 문서입니다. 다음의 개론은 프로토콜 버퍼에 대한 대략적인 설명과 함께, 시작하기 위해서는 무엇이 필요한지 알려줄 것입니다. 읽고 난 후엔, [튜토리얼](https://developers.google.com/protocol-buffers/docs/tutorials)을 따라해보거나 [프로토콜 버퍼 인코딩](https://developers.google.com/protocol-buffers/docs/encoding)에 대해서 더 자세히 알아볼 수도 있겠죠. 앞서 언급한 세 종류의 언어들에 대해서 API [참고 문서](https://developers.google.com/protocol-buffers/docs/reference/overview)는 `.proto` 파일 작성에 필요한 각 [언어 별 가이드](https://developers.google.com/protocol-buffers/docs/proto) 뿐만 아니라 [스타일 가이드](https://developers.google.com/protocol-buffers/docs/style)도 제공합니다.

## 프로토콜 버퍼란?
프로토콜 버퍼는 구조화된 데이터를 직렬화할 때 사용되는 유연하고, 효율적이며, 자동화된 매커니즘입니다. XML 포맷에 비해서 더 작고, 빠르며, 간단합니다.  You define how you want your data to be structured once, then you can use special generated source code to easily write and read your structured data to and from a variety of data streams and using a variety of languages. 또한 이전의 데이터 구조에 대응되어 만들어진 기존의 프로그램의 변경 없이 새로운 데이터 구조로 업데이트할 수도 있습니다.

## 동작 방식
`.proto` 파일에 직렬화할 데이터 정보를 message 타입으로 정의하면 됩니다. 각각의 protocol buffer message는 일련의 이름-값 쌍을 포함한 정보의 최소 논리 단위입니다. 다음은 person에 대한 정보를 포함한 message에 대해서 정의한`.proto` 파일 예제입니다.

```
message Person {
  required string name = 1;
  required int32 id = 2;
  optional string email = 3;

  enum PhoneType {
    MOBILE = 0;
    HOME = 1;
    WORK = 2;
  }

  message PhoneNumber {
    required string number = 1;
    optional PhoneType type = 2 [default = HOME];
  }

  repeated PhoneNumber phone = 4;
}
```