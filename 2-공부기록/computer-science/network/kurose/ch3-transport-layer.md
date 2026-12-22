## Transport layer: services
- provide **logical communication** between application processes running on different hosts
- transport protocols actions in end systems 
- TCP, UDP가 있습니다. 

### Transport vs network layer : 차이가 뭐죠? 
- Transport layer는 processes간의 통신
- network layer는 host들간의 통신을 의미합니다. 

### Transport Layer Action(sender)
1.  애플리케이션 데이터를 세그먼트로 구성하고 각 세그먼트에 헤더를 추가한다. 
2. 그 후 네트워크 계층에 전송합니다. 

### Transport Layer Action(receiver)
1. 네트워크 계층에서 받은 세그먼트의 header value를 확인 
2. application -layer message 를 가져옴
3. 들어온 메시지를 각 프로세스에 알맞게 할당합니다.(demultiplex)

## 2. Multiplexing/ demultiplexing
multiplexing: 여러 socket에서의 데이터에 transport header를 붙여 네트워크 계층으로 전달합니다. 
demultiplexing: 들어온 데이터를 transport header를 이용해 각 소켓에 알맞게 할당합니다. 

### connectionless demultiplexing
- UDP 헤더에 포함되는 정보 (source port number & destination port number) 
- UDP는 일반적으로 목적지 포트 번호를 중심으로 수신 소켓을 식별합니다. 

### connection oriented demultiplexing
- In TCP, four-tuple(source ip, port number & destination IP, port number)가 소켓을 구분하는 식별자로 사용됩니다. 

## 3. Connectionless transport: UDP
