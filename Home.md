# 🚌 COMBUS Backend API 

## ✅공통 요청/응답 형식
1. 요청 데이터 형식: json 등
2. 응답 성공, 실패 여부: success 필드에서 성공 실패 설명/상태 코드를 통해 제공

## ✅공통 에러
만약 API 간 공통되는 에러 코드가 존재한다면, 문서의 한 섹션에 에러 코드를 모아두고 관리를 하는 것이 효율적입니다. 문서의 한 섹션에 공통 에러를 제공하면 각 API에 에러 코드를 각각 추가하지 않아도 되고, 변경도 한 곳에만 하면 되니 테크니컬라이터 입장에서는 문서 정합성 유지에도 큰 도움이 됩니다.

## ✅가이드
* 사전 작업
  * 시작 가이드에는 사전에 인증키(App key)를 어떻게 발급할 수 있고 어떤 용도로 사용되는지 상세히 설명되어야 합니다.
* API 사용 시퀀스
  *  API 사용 시퀀스가 존재한다면 넘버링 형식으로 시퀀스를 정리하는 것이 좋습니다.

## ✅API 리스트업
|API종류|API명|Method|URL|설명|완료|
|:---|:---|:---:|:---:|:---|:-:|
|장애인|[로그인](https://github.com/GDSC-COMBUS/Combus-Backend/wiki/%E2%99%BF-%EC%9E%A5%EC%95%A0%EC%9D%B8-%EB%A1%9C%EA%B7%B8%EC%9D%B8)| `POST` | /users/login |지급 받은 회원 번호로 로그인|✅|
||[홈화면](https://github.com/GDSC-COMBUS/Combus-Backend/wiki/%E2%99%BF-%EC%9E%A5%EC%95%A0%EC%9D%B8-%ED%99%88%ED%99%94%EB%A9%B4)|`GET`|/users/home|예약 내역 존재시 예약 내역 출력 / 없으면 예약하기 버튼||
||[버스 번호 확인용 웹캠](https://github.com/GDSC-COMBUS/Combus-Backend/wiki/%E2%99%BF-%EC%9E%A5%EC%95%A0%EC%9D%B8-%EB%B2%84%EC%8A%A4-%EB%B2%88%ED%98%B8-%ED%99%95%EC%9D%B8%EC%9A%A9-%EC%9B%B9%EC%BA%A0)|||시각 장애인용 버스 번호 확인 웹캠||
||[예약1: 승차 정류소 검색](https://github.com/GDSC-COMBUS/Combus-Backend/wiki/%E2%99%BF-%EC%9E%A5%EC%95%A0%EC%9D%B8-%EC%98%88%EC%95%BD%ED%95%98%EA%B8%B01-%E2%80%90-%EC%8A%B9%EC%B0%A8-%EC%A0%95%EB%A5%98%EC%86%8C-%EA%B2%80%EC%83%89)|`POST`|/users/reservation/board|직접 검색 / 혹은 음성 입출력||
||[예약2: 버스 검색](https://github.com/GDSC-COMBUS/Combus-Backend/wiki/%E2%99%BF-%EC%9E%A5%EC%95%A0%EC%9D%B8-%EC%98%88%EC%95%BD%ED%95%98%EA%B8%B02-%E2%80%90-%EB%B2%84%EC%8A%A4-%EA%B2%80%EC%83%89)|`POST`|/users/reservation/board/bus|직접 검색 / 혹은 음성 입출력||
||[예약3: 하차 정류소 검색](https://github.com/GDSC-COMBUS/Combus-Backend/wiki/%E2%99%BF-%EC%9E%A5%EC%95%A0%EC%9D%B8-%EC%98%88%EC%95%BD%ED%95%98%EA%B8%B03-%E2%80%90-%ED%95%98%EC%B0%A8-%EC%A0%95%EB%A5%98%EC%86%8C-%EA%B2%80%EC%83%89%ED%95%98%EA%B8%B0)|`POST`|/users/reservation/board/bus/drop|직접 검색 / 혹은 음성 입출력||
|버스 기사|[로그인](https://github.com/GDSC-COMBUS/Combus-Backend/wiki/%F0%9F%91%AE-%EB%B2%84%EC%8A%A4-%EA%B8%B0%EC%82%AC-%EB%A1%9C%EA%B7%B8%EC%9D%B8)|`POST`|/drivers/login|지급 받은 회원 번호로 로그인|✅|
||[홈화면]()|||승차 중, 하차 예정 승객 정보 출력||
||[탑승 중 승객 정보]()|||탑승 중인 승객의 하차 정보||
||[탑승 예정 승객 정보]()|||탑승 예정인 승객의 승차 정류소 및 특이 사항||
||[다음 정류소 알림]()|||다음 정류소 특이사항 알림||


## ✅참고
* [카카오엔터프라이즈 기술블로그 Tech&(테크앤):티스토리](https://tech.kakaoenterprise.com/127)
* [kakao i 기술문서](https://docs.kakaoi.ai/)