### 프로그램 용도
- KICT에서 2024년 경 기획한 소프트웨어
- SWAT-K의 output data (RCH) 를 재구성하여 활용도를 개선(reach 단위 구분, 집계 등)
- 첨두유량 산출시 KICT 계산식 적용 (출력 폴더에 Max_step3_equation.csv 으로 식 저장)

### 사용법(v2026.09.18.47)
- OS 조건 : Windows 10 or 11
- 사전 설치 : MS .NET 9 (닷넷 9) 구비
  - SDK 또는 .NET 데스크톱 런타임이 아닌 소용량 .NET 런타임 만 설치해도 충분
  - 필요시 아래 참고 설치
  - https://dotnet.microsoft.com/ko-kr/download/dotnet/9.0
  - https://dotnet.microsoft.com/ko-kr/download/dotnet/thank-you/runtime-9.0.10-windows-x64-installer
  - https://dotnet.microsoft.com/ko-kr/download/dotnet/thank-you/runtime-9.0.20-windows-x64-installer
- program download : https://share.hermesys.co.kr/tmp/swat/program/
- 사용자 식에서 제곱근은 Sqrt, 제곱은 Pow(x,2), 자연로그는 Log(x,Exp(1))로 표현됨
- cmd.exe 에서 call 사용법 예시  
```console
>KICT_SWAT_Converter_2026.exe E:\swat\output_daily.rch E:\swat\file.cio "0.5 * v0 + 0.5 * v2 + (2 * v1 - v0 - v2) /2"
```
```console
>KICT_SWAT_Converter_2026.exe E:\swat\output_daily.rch E:\swat\file.cio "Sqrt(v0)+Pow(v1,2)+Log(v2,Exp(1))"
```    


### Version History
#### v20251027
- 검증조건 "2019년 11번 reach에서 첨두홍수량 수치가 OOO가 나와야 한다."
- 2025.10.27 KICT 미팅에서 이정은 박사님 : "정상적으로 나옴"

#### v20251031
- KICT sample(2건, 2025.5월, 2025.10월)에 대하여 run하여 나온 결과물은 v20251027과 일치함

#### v20251104
- KICT 추가 요청 반영 (reach 합친 CSV 2종 추가)
- K 지정 및 K 활용한 max 산출
- cmd.exe 에서 call 사용법 예시. 맨우측에 K 지정(K=2인 경우)
  - \>swatk2025_rch.exe E:\swat\output_daily.rch E:\swat\file.cio 2

-------------------------------------------------------------------------------
  
#### v2026.09.03.13
- 500개까지 소유역 처리 가능 (2025년 버전의 한계는 100개) 
- 속도 : 2025년 버전 대비 대략 30배(78건 소유역 data의 경우)     
- 검증 : (78건 소유역 data의 경우) 결과 file은 v20251104의 수행과 완전 일치    
    
#### v2026.09.04.24    
- 사용자 식 지정 기능. (3번째 switch가 이제 K 아니고 사용자 식. 단 사칙연산 수준만 가능)

#### v2026.09.04.26
- 사용자 식이 적용되는 ..Max_step3.csv 에서 소수점 2자리 출력

#### v2026.09.14.31
- 출력 folder에 timestamp 적용하여 input file과 구분

#### v2026.09.18.32
- 특정 year, reach 에서 모든 유량이 0 인 경우, 오류 발생하지 않도록 조치

#### v2026.09.18.47
- 사용자 식에서 제곱근, 제곱, 로그 지원 추가

#### 향후 버전 반영 예정
- TEST에 따른 안정화

-------------------------------------------------------------------------------

