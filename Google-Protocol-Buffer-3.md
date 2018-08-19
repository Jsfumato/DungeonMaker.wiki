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

위의 예제에서 볼 수 있듯이, message의 포맷은 간단합니다. 각각의 message 타입은 고유 번호가 부여된 하나 또는 그 이상의 필드로 구성되며, 각각의 필드는 이름과 함께 integer, floating-point, boolean, string, raw byte, 또는 위에 나온 예제처럼 다른 프로토콜 버퍼 message 중 하나의 타입을 가질 수 있습니다. (위에서 볼 수 있듯이 message는 message 내에 계층적으로 정의될 수도 있습니다.) 각각의 field는 `optional`, `required`, 그리고 `repeated`로 정의될 수 있습니다. `.proto` 파일 작성법에 대한 더 자세한 정보는 [프로토콜 버퍼 가이드](https://developers.google.com/protocol-buffers/docs/proto)에서 확인할 수 있습니다.

message들을 정의했다면, 프로토콜 버퍼 컴파일러를 실행해서 목표로 하는 언어에 맞춰진 데이터 접근 class들을 생성할 수 있습니다. 이 클래스들은 각각의 필드에 대한 접근자(accessor)들과, 구조화된 message 타입 <-> raw byte 로 전환시킬 수 있는 메소드들을 제공합니다. 예를 들어 당신이 사용하는 언어가 C++일 때 위의 예제를 컴파일한다면 `Person`이라고 불리는 클래스가 생성되게 됩니다. 이후 어플리케이션을 개발할 때 이 클래스를 사용하면 `Person` 프로토콜 버퍼 message를 populate하거나 직렬화하거나, 또는 retrieve할 수 있습니다. 코드로 작성하게 되면 다음과 같습니다.:

```
Person person;
person.set_name("John Doe");
person.set_id(1234);
person.set_email("jdoe@example.com");
fstream output("myfile", ios::out | ios::binary);
person.SerializeToOstream(&output);
```
나중에, message를 읽어들이려면 다음과 같이 작성하면 됩니다:
```
fstream input("myfile", ios::in | ios::binary);
Person person;
person.ParseFromIstream(&input);
cout << "Name: " << person.name() << endl;
cout << "E-mail: " << person.email() << endl;
```

나중에 backwards 의존성을 해치지 않고도 message 구조에 새로운 field를 추가할 수 있습니다. 이전 binary는 데이터를 읽어들일 때 새로운 필드를 무시하도록 동작합니다. 따라서 만약 의사소통 프로토콜에 프로토콜 버퍼를 데이터 구조로써 사용하고 있다면, 이전의 코드를 망가뜨릴 걱정없이 기존 사용하던 프로토콜을 확장시킬 수 있습니다.

생성된 프로토콜 버퍼 코드를 사용하는 것에 대한 완벽한 reference는 [API 레퍼런스 섹션](https://developers.google.com/protocol-buffers/docs/reference/overview)에서 찾아볼 수 있습니다. 프로토콜 버퍼 message들이 인코딩되는 원리는 [프로토콜 버퍼 인코딩](https://developers.google.com/protocol-buffers/docs/encoding) 페이지에서 확인할 수 있습니다.

## XML을 사용하지 않는 이유
프로토콜 버퍼는 XML을 직렬화 구조로 사용하는 것에 비해서 많은 이점이 있습니다.
* 더 간단하고
* 3 ~ 10배 작으면서
* 20 ~ 100배 빠르고
* 덜 애매모호하고 (더 직관적이고)
* 프로그래밍할 때 더 쉽게 사용할 수 있습니다.

예를 들어서 XML 파일에서 `name`과 `email` 데이터를 갖는 `person` 모델을 만들기 위해서는 다음과 같이 작성해야합니다:
```
<person>
    <name>John Doe</name>
    <email>jdoe@example.com</email>
</person>
```
이와 동일한 프로토콜 버퍼 message는 다음과 같이 작성하면 됩니다:
```
# Textual representation of a protocol buffer.
# This is *not* the binary format used on the wire.
person {
  name: "John Doe"
  email: "jdoe@example.com"
}
```

이 message가 프로토콜 버퍼 [바이너리 형태](https://developers.google.com/protocol-buffers/docs/encoding)(위의 텍스트 형태는 그저 디버깅하고 수정하기 편하게 하도록 사람이 보기 편하게 표현한 것입니다.)로 인코딩되면, 읽어들일 때 100-200 nanoseconds 정도 소요되며 길이가 28바이트 정도되는 배열이 됩니다. XML 버전은 공백을 제거했을 때 최소한 69바이트의 길이를 가지게되며, 읽어들일 때 5,000 ~ 10,000 nanoseconds 정도가 소요됩니다.

또한 protocol buffer를 다루는 것이 훨씬 쉽습니다:
```
cout << "Name: " << person.name() << endl;
cout << "E-mail: " << person.email() << endl;
```
XML을 사용할 때는 다음과 같이 코드를 작성해야 합니다:
```
cout << "Name: "
     << person.getElementsByTagName("name")->item(0)->innerText()
     << endl;
cout << "E-mail: "
     << person.getElementsByTagName("email")->item(0)->innerText()
     << endl;
```

그렇지만, protocol buffer가 XML보다 항상 나은 선택이라는 것은 아닙니다. 예를 들어서, 프로토콜 버퍼는 텍스트를 포함한 구조체를 쉽게 인터리브(interleave)할 수 없기 때문에 텍스트 기반의 문서를 만들기에 적합한 형태는 아닙니다. 덧붙여서, XML은 사람이 읽고 수정하기에 쉬운 반면에 프로토콜 버퍼는 최소한 그 native 형태에 한해서는 그렇지 않습니다. 또한 XML는 독립적으로 이해가 가능합니다(delf-describing)(?). 프로토콜 버퍼는 message 정의(.proto 파일)를 갖고 있을 때만 의미가 있습니다.

## 딱 저를 위한 해결책같네요! 어디부터 시작하면 될까요?
[패키지를 다운로드](https://developers.google.com/protocol-buffers/docs/downloads.html)하세요. 이 패키지는 Java, Python, 그리고 C++ 프로토콜 버퍼 컴파일러에 대한 완전한 코드를 포함하고 있을 뿐만 아니라, I/O과 테스트를 위한 클래스들도 포함하고 있습니다. 사용할 컴파일러를 빌드하고 설치하기 위해서는 `README` 파일의 설명을 읽고 따라하세요.

준비가 완료된 후에는, 사용하는 언어에 맞는 [튜토리얼](https://developers.google.com/protocol-buffers/docs/tutorials)을 따라해보세요. 프로토콜 버퍼를 사용하는 간단한 애플리케이션을 만드는 과정을 하나하나 따라할 수 있습니다.

## proto3 소개
가장 최신 버전인 프로토콜 버퍼 버전 3 (이하 proto3) [릴리즈](https://github.com/google/protobuf/releases)에는 프로토콜 버퍼 버전 2 (이하 proto2)에 존재하던 기능들을 제공할 뿐만 아니라, 지원되는 언어들이 몇 가지 추가되었습니다. Proto3에서는 프로토콜 버퍼 언어를 사용하는 것과 를 간략화했고, 








==============================
Introducing proto3

Our most recent version 3 release introduces a new language version - Protocol Buffers language version 3 (aka proto3), as well as some new features in our existing language version (aka proto2). Proto3 simplifies the protocol buffer language, both for ease of use and to make it available in a wider range of programming languages: our current release lets you generate protocol buffer code in Java, C++, Python, Java Lite, Ruby, JavaScript, Objective-C, and C#. In addition you can generate proto3 code for Go using the latest Go protoc plugin, available from the golang/protobuf Github repository. More languages are in the pipeline.

Note that the two language version APIs are not completely compatible. To avoid inconvenience to existing users, we will continue to support the previous language version in new protocol buffers releases.

You can see the major differences from the current default version in the release notes and learn about proto3 syntax in the Proto3 Language Guide. Full documentation for proto3 is coming soon!

(If the names proto2 and proto3 seem a little confusing, it's because when we originally open-sourced protocol buffers it was actually Google's second version of the language – also known as proto2. This is also why our open source version number started from v2.0.0).
A bit of history

Protocol buffers were initially developed at Google to deal with an index server request/response protocol. Prior to protocol buffers, there was a format for requests and responses that used hand marshalling/unmarshalling of requests and responses, and that supported a number of versions of the protocol. This resulted in some very ugly code, like:

 if (version == 3) {
   ...
 } else if (version > 4) {
   if (version == 5) {
     ...
   }
   ...
 }

Explicitly formatted protocols also complicated the rollout of new protocol versions, because developers had to make sure that all servers between the originator of the request and the actual server handling the request understood the new protocol before they could flip a switch to start using the new protocol.

Protocol buffers were designed to solve many of these problems:

    New fields could be easily introduced, and intermediate servers that didn't need to inspect the data could simply parse it and pass through the data without needing to know about all the fields.
    Formats were more self-describing, and could be dealt with from a variety of languages (C++, Java, etc.)

However, users still needed to hand-write their own parsing code.

As the system evolved, it acquired a number of other features and uses:

    Automatically-generated serialization and deserialization code avoided the need for hand parsing.
    In addition to being used for short-lived RPC (Remote Procedure Call) requests, people started to use protocol buffers as a handy self-describing format for storing data persistently (for example, in Bigtable).
    Server RPC interfaces started to be declared as part of protocol files, with the protocol compiler generating stub classes that users could override with actual implementations of the server's interface.

Protocol buffers are now Google's lingua franca for data – at time of writing, there are 48,162 different message types defined in the Google code tree across 12,183 .proto files. They're used both in RPC systems and for persistent storage of data in a variety of storage systems. 