<aside>

Unity 프로젝트를 진행하면서 구현했던 TableGenerator를 
언리얼의 DataTable 을 이용해서 만든 내용을 기록

</aside>

### Unity와 Unreal의 데이터 관리 방식

**Unity에서 사용했던 방식**

- 엑셀 파일로 데이터 관리했음
    - 과정
    ![image](https://github.com/user-attachments/assets/63ac0c86-9ccc-4abb-a693-22d63990527c)
    
- .byte 파일을 사용한 이유는 다음과 같았다.
    - Json/XML 형식으로 데이터를 파싱하는데 시간이 오래걸림
    (대규모 데이터를 다루게 되면 시간이 오래걸렸다.)
    - 텍스트 파싱 없이 메모리로 바로 읽어 메모리로 읽을 수 있어서 로드 속도가 빨랐다.
    - Json/XML 최소한의 데이터만 저장하기 때문에 용량이 적게들었음

**Unreal에서는 어떻게 적용을 했는가?**

- 언리얼에는 DataTable을 이용해서 만들었다.
- 언리얼 DataTable의 장점은 다음과 같다.
    - CSV, Json의 파일을 읽어 데이터 관리할 수 있음
    - 블루 프린트에서도 사용이 가능
- 적용과정
    - 전반적인 과정 요약
        ![image 1](https://github.com/user-attachments/assets/87a24f04-ccff-46af-bb5f-217a60624443)

        
    - TableGenerator Plugin구현
        - CSV 파일로 저장된 데이터를 기반으로 코드 생성 및 데이터 자동등록 진행

          ![image 2](https://github.com/user-attachments/assets/7ca790b2-01a3-4c45-87e6-847e4ec17a33)

            
        - Make Data Table
            - CSV파일로 저장된 데이터 파일을 기반으로 클래스를 자동으로 생성하도록 구현
            - 파이썬을 이용해 EnumGenerator.py와 [TableGenerator.py](http://TableGenerator.py) 구현해 해당 코드를 실행하도록 구현
            - 파이썬 작업한 코드 일부
                
                ![image 3](https://github.com/user-attachments/assets/a86f5bda-aae3-4dfa-b6f0-50f003414514)
                
            - .py 파일을 실행할 수 있도록 만든구현 일부
                
                ![image 4](https://github.com/user-attachments/assets/e817c417-fb96-40e2-9eec-f0d40758cbe8)
                
        - Import CSV Data
            - 생성된 Data Table 파일을 기반으로 CSV 데이터를 Export 하도록 구현
            - 이때 데이터를 등록하면서 직렬화를 진행해 .byte 파일을 저장할 수 있도록 구현함
                - 문제상황
                    - 만약 패키징에 .byte 파일을 로드하려면 다음과 같이 설정해야한다.
                      - 프로젝트 세팅 -> 패키징 -> 고급 -> 패키지 추가 비에셋 디렉터리에 byte파일이 저장되어있는 경로를 등록해야한다.
                    - 해당 부분을 구현하다가 이전의 FArchieve 직렬화는 해당 오류가 없다가 최근 버전부터 생기는 문제인거 같다.
                        
                        ```cpp
                        FArchive does not support FObjectPtr serialization. Use FArchiveUObject instead.
                        ```
                        
                    - 다음과 같은 방법으로 해당 부분의 오류를 해결했음
                        
                        ```cpp
                        TArray<uint8> BinaryData;
                        FMemoryWriter MemoryWriter(BinaryData, true);
                        FObjectAndNameAsStringProxyArchive Ar(MemoryWriter, false);
                        ```