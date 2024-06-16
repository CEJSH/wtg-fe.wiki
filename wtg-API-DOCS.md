# Swagger API Docs
![img](https://github.com/CEJSH/wtg-fe/assets/95568006/9e2e8690-b55a-444d-b1e0-f20f92a0d816)
# 법정동별 건축 인허가 정보 생성 API
파라미터로 전달한 법정동의 건축 인허가 정보를 생성한다.
## Endpoint
`GET /construction/create-data`
## Request
## Response
```
{
   "data" : [
      {  
         mgmPmsrgstPk: '11650-1000000000000000062579',
         sigunguCd: '11650',
         bjdongCd: '10800',
         platPlc: '서울특별시 서초구 서초동 1555-11번지',
         bldNm: '비엠케이빌딩',
         stcnsSchedDay: '20230109',
         stcnsDelayDay: ' ',
         realStcnsDay: '20230109',
         archPmsDay: '20221006',
         useAprDay: '20231208',
         archGbCdNm: '신축',
         archGbCd: '0100',
         platArea: '193.600000000',
         archArea: '96.720000000',
         bcRat: '49.960000000',
         totArea: '565.690000000',
         vlRatEstmTotArea: '423.290000000',
         vlRat: '218.641500000',
         mainPurpsCd: '04000',
         mainPurpsCdNm: '제2종근린생활시설',
         crtnDay: '20231211',
         rnum: 4129
      },
      {
         mgmPmsrgstPk: '11650-1000000000000000142924',
         sigunguCd: '11650',
         bjdongCd: '10800',
         platPlc: '서울특별시 서초구 서초동 1675-7번지',
         bldNm: '디앤비빌딩',
         stcnsSchedDay: '20230210',
         stcnsDelayDay: ' ',
         realStcnsDay: '20230214',
         archPmsDay: '20221115',
         useAprDay: '20230626',
         archGbCdNm: '증축',
         archGbCd: '0200',
         platArea: '330.600000000',
         archArea: '186.390000000',
         bcRat: '56.380000000',
         totArea: '2429.520000000',
         vlRatEstmTotArea: '2047.870000000',
         vlRat: '619.440000000',
         mainPurpsCd: '14000',
         mainPurpsCdNm: '업무시설',
         crtnDay: '20230628',
         rnum: 6111
      } ...
   ]
}
```
## HTTP Status Code
|HTTP Status Code|Description|
|:---|:---:|
|201 Created|해당 법정동의 데이터 생성 성공|
|400 Bad Request|법정동 입력 오류|

# 법정동별 건축 인허가 정보 조회 API
파라미터로 전달한 법정동의 건축 인허가 정보를 조회한다
## Endpoint
`GET /construction/get-by-searched-region`
## Request
## Response
```
{
   "data" : [
      {  
         mgmPmsrgstPk: '11650-1000000000000000062579',
         sigunguCd: '11650',
         bjdongCd: '10800',
         platPlc: '서울특별시 서초구 서초동 1555-11번지',
         bldNm: '비엠케이빌딩',
         stcnsSchedDay: '20230109',
         stcnsDelayDay: ' ',
         realStcnsDay: '20230109',
         archPmsDay: '20221006',
         useAprDay: '20231208',
         archGbCdNm: '신축',
         archGbCd: '0100',
         platArea: '193.600000000',
         archArea: '96.720000000',
         bcRat: '49.960000000',
         totArea: '565.690000000',
         vlRatEstmTotArea: '423.290000000',
         vlRat: '218.641500000',
         mainPurpsCd: '04000',
         mainPurpsCdNm: '제2종근린생활시설',
         crtnDay: '20231211',
         rnum: 4129
      },
      {
         mgmPmsrgstPk: '11650-1000000000000000142924',
         sigunguCd: '11650',
         bjdongCd: '10800',
         platPlc: '서울특별시 서초구 서초동 1675-7번지',
         bldNm: '디앤비빌딩',
         stcnsSchedDay: '20230210',
         stcnsDelayDay: ' ',
         realStcnsDay: '20230214',
         archPmsDay: '20221115',
         useAprDay: '20230626',
         archGbCdNm: '증축',
         archGbCd: '0200',
         platArea: '330.600000000',
         archArea: '186.390000000',
         bcRat: '56.380000000',
         totArea: '2429.520000000',
         vlRatEstmTotArea: '2047.870000000',
         vlRat: '619.440000000',
         mainPurpsCd: '14000',
         mainPurpsCdNm: '업무시설',
         crtnDay: '20230628',
         rnum: 6111
      } ...
   ],
   "total": 80
}
```
## HTTP Status Code
|HTTP Status Code|Description|
|:---|:---:|
|201 Created|해당 법정동의 데이터 조회 성공|
|404 Not Found|해당 법정동 데이터 없음|
