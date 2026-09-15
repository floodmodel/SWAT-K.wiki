### 사전 사용 조건
- QGIS v4.2.2에서 개발/테스트됨
- KICT_SWAT_Converter version 2026.09.14.31을 사용

### 사용방법
- plugin 설치 (QGIS official repository 적용중) https://share.hermesys.co.kr/tmp/swat/program/ 에서 QGIS-plugin-swat_k_v202060915_1050.zip 이후 버전 사용 가능 
- plugin이 부착되면 Icon 2개를 사용하여 기능 사용
<img width="800" height="128" alt="icons" src="https://github.com/user-attachments/assets/1c6e4ded-9935-4595-bb44-1890fc028b99" />

#### Run 기능
<img width="662" height="352" alt="run" src="https://github.com/user-attachments/assets/b917b7e3-537a-4c41-b6d6-00620e2c2916" />


- 각 file의 경로를 지정
- 사용자 식은 사칙연산 수준으로 조정 가능
- 소유역 건수 등이 증가하는 경우 장시간 Run이 발생할 수 있음

#### View 기능
- QGIS Map에 부착된 소유역 폴리곤 layer가 활용됨
- 해당 DATA Folder 지정 
- 조회 대상 소유역 Layer와 소유역 번호 구분 필드를 지정

<img width="882" height="1060" alt="view" src="https://github.com/user-attachments/assets/ee6d5166-8744-46d4-bccc-4559aa70a0c2" />

- 조회 대상 소유역과(combobox or mouseclick) 대상 연도를 지정
- [지도에서 마우스로 선택] 기능을 사용하여 지도의 소유역을 Click 하여 지정 가능
<img width="976" height="788" alt="view-map" src="https://github.com/user-attachments/assets/87e65f41-9398-4d3c-b15f-2f8e03ee6f7e" />

