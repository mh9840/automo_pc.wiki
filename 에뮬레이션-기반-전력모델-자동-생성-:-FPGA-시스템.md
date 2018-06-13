### **[ 목차 ]**

1. [[ 시스템 목적 ]](https://github.com/mh9840/automo_pc/wiki/%EC%97%90%EB%AE%AC%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B8%B0%EB%B0%98-%EC%A0%84%EB%A0%A5%EB%AA%A8%EB%8D%B8-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1-%3A-FPGA-%EC%8B%9C%EC%8A%A4%ED%85%9C/_edit#-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EB%AA%A9%EC%A0%81-)

2. [[ 시스템 구조 ]](https://github.com/mh9840/automo_pc/wiki/%EC%97%90%EB%AE%AC%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B8%B0%EB%B0%98-%EC%A0%84%EB%A0%A5%EB%AA%A8%EB%8D%B8-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1-%3A-FPGA-%EC%8B%9C%EC%8A%A4%ED%85%9C/_edit#-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%A1%B0-)

3. [[ 시스템 구성 ]](https://github.com/mh9840/automo_pc/wiki/%EC%97%90%EB%AE%AC%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B8%B0%EB%B0%98-%EC%A0%84%EB%A0%A5%EB%AA%A8%EB%8D%B8-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1-%3A-FPGA-%EC%8B%9C%EC%8A%A4%ED%85%9C/_edit#-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%84%B1-)

4. [[ 사용 IP Core ]](https://github.com/mh9840/automo_pc/wiki/%EC%97%90%EB%AE%AC%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B8%B0%EB%B0%98-%EC%A0%84%EB%A0%A5%EB%AA%A8%EB%8D%B8-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1-%3A-FPGA-%EC%8B%9C%EC%8A%A4%ED%85%9C/_edit#-%EC%82%AC%EC%9A%A9-ip-core-)

5. [[ Avalon-MM Slave ]](https://github.com/mh9840/automo_pc/wiki/%EC%97%90%EB%AE%AC%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B8%B0%EB%B0%98-%EC%A0%84%EB%A0%A5%EB%AA%A8%EB%8D%B8-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1-%3A-FPGA-%EC%8B%9C%EC%8A%A4%ED%85%9C/_edit#-avalon-mm-slave-)

6. [[ 데이터 전송 경로 ]](https://github.com/mh9840/automo_pc/wiki/%EC%97%90%EB%AE%AC%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B8%B0%EB%B0%98-%EC%A0%84%EB%A0%A5%EB%AA%A8%EB%8D%B8-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1-:-FPGA-%EC%8B%9C%EC%8A%A4%ED%85%9C#-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%A0%84%EC%86%A1-%EA%B2%BD%EB%A1%9C-)

7. [[ 사용자 인터페이스 ]](https://github.com/mh9840/automo_pc/wiki/%EC%97%90%EB%AE%AC%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B8%B0%EB%B0%98-%EC%A0%84%EB%A0%A5%EB%AA%A8%EB%8D%B8-%EC%9E%90%EB%8F%99-%EC%83%9D%EC%84%B1-%3A-FPGA-%EC%8B%9C%EC%8A%A4%ED%85%9C/_edit#-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%9D%B8%ED%84%B0%ED%8E%98%EC%9D%B4%EC%8A%A4-)

&nbsp;

***

&nbsp;

### **[ 시스템 목적 ]**

* 사용자의 Custom IP 모듈로부터 받은 데이터를 Ethernet(이더넷) 통신으로 Host PC로 전송하는 하드웨어 시스템 구현.
* FPGA 보드는 Altera사의 DE2-115 FPGA Development and Education Board를 사용.
* 시스템 제어는 Altera Monitor Program의 Terminal Interface를 통해 수행.

&nbsp;

### **[ 시스템 구조 ]**

<img src="https://user-images.githubusercontent.com/37929855/41332303-46367312-6f18-11e8-92f9-70a27856477f.jpg">

① : 사용자 Custom IP

② : 이더넷 통신을 위한 모듈

그림 1. 시스템 다이어그램

&nbsp;

### **[ 시스템 구성 ]**

* **Nios II Processor 기반 FPGA 시스템**
    * Quartus II 프로그램의 Qsys Tool을 이용한 Nios System 구성
    * Altera사 제공 IP Core 사용
    * Avalon Interface를 통해 시스템 연결

* **JTAG UART 모듈을 통한 Host PC와의 통신**
    * 시스템 제어 명령 입력 (PC <-> FPGA)

* **FPGA의 PHY Device를 통한 Ethernet 통신**
    * PHY Chip : Marvell 88E1111
    * Ethernet Port : RJ45 Connector

&nbsp;

### **[ 사용 IP Core ]**	

* **Nios II Processor**
    * Altera사에서 제공하는 general purpose RISC Processor
    * Altera사에서 제공하는 API를 사용하기 위한 필수 요소
        * 시스템 제어 및 동작을 위한 API 함수 사용

* **JTAG UART**
    * JTAG를 통한 내부 디버깅 가능
    * Host PC와의 통신 (Terminal I/O)

* **Triple-Speed Ethernet (TSE)**
    * 10/100/1000-Mbps Ethernet MAC 지원
    * PHY Device와 연결, Ethernet 포트를 통한 Ethernet 패킷 송/수신
    * 사용 이유 :
        * IP Core User Guide 제공 – 이용/이해 쉬움
        * API 함수 제공 – 설정 및 동작 간편
        * 빠르고 간단한 시스템

* **Scatter-Gather Direct Memory Access (SGDMA) Controller**
    * 시스템 구성 간 빠른 데이터 전송
    * 데이터 전송, 데이터 결합, 데이터 분리
        * (continuous <-> non-continuous)
    * 본 시스템에서의 역할 :
        * Transmit (Memory to Stream) : 입력 데이터로 전송할 이더넷 패킷 생성
        * Receive (Stream to Memory) : 수신한 이더넷 패킷으로부터 데이터 추출

* **Memory (RAM)**
    * 시스템에서 사용할 메모리
    * Main Memory : Nios II Processor 및 전체 시스템에서 사용할 메모리
    * Descriptor Memory : 이더넷 통신 모듈에서 사용할 descriptor 정보

* **ALTPLL (Altera PLL)**
    * Altera Phase-Locked Loop : 입/출력 시그널들의 phase 동기화
        * 여러 주파수의 clock 생성
        * TSE의 10/100/1000 Mbps 전송 속도 제어

* **ALTDDIO_OUT (DDIO_OUT)**
    * 출력 clock을 PHY 칩과 정확하게 edge-align

* **사용자 Custom IP**
    * 사용자가 작성한 Custom IP 모듈
    * Qsys Tool의 Component 추가 기능을 통해 생성
    * Avalon Interface 구현을 통한 시스템 연결
        * Avalon Memory Mapped Slave Interface (Avalon-MM Slave)
        * 모듈 내 레지스터 변수들에 접근 – Read/Write.

&nbsp;

### **[ Avalon-MM Slave ]**

* 사용자 Custom IP 모듈에 구현하는 인터페이스
* Custom IP에 대한 Write, Custom IP로부터 Read 기능 수행

<img src="https://user-images.githubusercontent.com/37929855/41331887-658397f6-6f16-11e8-967b-5efba5b60a4e.jpg" width="650">

그림 2. 간단한 Avalon-MM Slave Interface 구성

<img src="https://user-images.githubusercontent.com/37929855/41331897-7048cfc6-6f16-11e8-90b5-c676a39cfe2d.jpg" width="500">
 
그림 3. 사용자 Custom IP Core Datapath 예제

&nbsp;

### [ 데이터 전송 경로 ]

<img src="https://user-images.githubusercontent.com/37929855/41332500-19d2b4ec-6f19-11e8-8069-a533e549e6c0.jpg" width="500">
 
그림 4. 데이터 전송 경로

* **전송 데이터 이동 경로 :**
1. 사용자 Custom IP에서 전송할 데이터 출력
2. Nios II Processor를 거쳐 Transmit SGDMA로 전달
3. 데이터를 이더넷 패킷으로 변환, TSE MAC Core로 전달
4. PHY Device를 통해 호스트 PC로 전송

* **수신 데이터 이동 경로 :**
1. 호스트 PC로부터 이더넷 패킷 수신
2. 수신한 이더넷 패킷을 Receive SGDMA로 전달
3. 수신한 이더넷 패킷으로부터 데이터 추출
4. Nios II Processor를 거쳐 데이터 저장

&nbsp;

### [ 사용자 인터페이스 ]

* **Altera Monitor Program을 이용한 사용자 인터페이스**
    * Nios II Processor와 JTAG UART를 통한 PC – FPGA 간 통신
    * FPGA 보드에 시스템 및 Software Application 컴파일 & 다운로드
    * Terminal Interface 제공 – User I/O

* **Software Application**
    * c 코드로 작성한 소프트웨어 어플리케이션
    * Altera사에서 제공하는 모듈 제어 API 함수 이용
        * 이더넷 패킷 생성 및 전송, 메모리 접근 등
        * 알고리즘 :

<img src="https://user-images.githubusercontent.com/37929855/41332502-1d0cee7a-6f19-11e8-988e-24c2aaf12565.jpg" width="500">
		 
그림 5. Software Application 알고리즘









