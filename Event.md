# 이벤트

<aside>

해당 문서는 붕괴 스타레일의 이벤트 콘텐츠를 모작한 내용을 기록한 문서이다.

</aside>

### 결과물

![-Clipchamp2-ezgif com-video-to-gif-converter (1)](https://github.com/user-attachments/assets/5df4f67d-9a0f-4b9f-8fdb-1de4435dd548)

**주요 기능**

- **이벤트 토글 및 배너 UI**
    - 선택한 이벤트 배너와 상세 정보를 실시간으로 업데이트하여 표시
- **RedDot 알림**
    - 클라이언트 로컬 저장소를 활용해 사용자가 이미 확인한 이벤트는 기록되며, 재접속 시 새 이벤트에만 레드닷 아이콘을 표시
- **이벤트 보상 처리**
    - 각 이벤트에 따른 보상 데이터를 UI로 보여주고, 서버 통신을 통해 보상 요청 처리를 진행
- **이벤트 만료 타이머**
    - 각 이벤트 만료 시간을 실시간으로 계산하여, 남은 시간을 UI에 표시하고 만료 시 자동으로 최신 이벤트 데이터를 갱신

### 분석 및 고려사항

**UI/UX 고려 사항**

- **토글 그룹 제어**
    - 이벤트 토글 버튼은 그룹 내에서 하나만 활성화되도록 설계하여, 사용자가 선택한 이벤트의 배너와 보상 정보가 직관적으로 표시해야 함
- **실시간 남은 시간 표시**
    - 각 이벤트의 만료 시간을 기준으로 타이머를 설정하여 이벤트 종료까지 남은 시간을 표시해야함
- **RedDot 알림**
    - 클라이언트 로컬 저장소에 이벤트 확인 기록을 저장하여, 재접속 시 이미 본 이벤트와 새 이벤트를 명확히 구분할 수 있어야 함

**서버 연동 및 확장성**

- **임시 데이터 기반 구현**
    - 현재는 실제 서버와의 통신 없이 임시 데이터를 활용해 이벤트 데이터를 처리해야 함
    - 향후 서버 연동 시, 클라이언트는 서버로부터 받은 데이터를 바탕으로 만료된 이벤트를 필터링하고, 보상 처리 결과를 동기화해야 함
- **모듈화된 아키텍쳐**
    - 이벤트 관련 기능(토글, 배너, 티켓, 타이머, 보상 처리 등)이 각각의 모듈로 분리되어 있어, 새로운 이벤트 유형이나 기능을 추가할 때 기존 코드를 최소한으로 수정할 수 있도록 설계해야 함

### 구현 내용

**이벤트 데이터 요청 및 갱신**

- 데이터 요청 및 업데이트
    - 위젯이 활성화되면 서버에 이벤트 데이터 동기화를 진행
    - 기존 이벤트와 비교하여 신규 이벤트는 추가하고, 만료된 이벤트는 제거
    - 주요 코드
        
        ```csharp
        TArray<UToggleData*> UpdateMailList;
        for (const FRequestEventData& EventData : EventDatas)
        {
            if (ExistingEventMap.Contains(EventData.TableId))
            {
                UToggleData* ExistingData = ExistingEventMap[EventData.TableId];
                UpdateMailList.Add(ExistingData);
                UpdateEventBanner(EventData.TableId);
                ExistingEventMap.Remove(EventData.TableId);
            }
            else
            {
                UPTEventToggleData* ToggleData = NewObject<UPTEventToggleData>(this);
                ToggleData->UniqueID = EventData.TableId;
                ToggleData->StartDate = EventData.StartDate;
                ToggleData->ExpireDate = EventData.ExpireDate;
                ToggleData->LoadUIData();
                UpdateMailList.Add(ToggleData);
                CreateEventBanner(EventData.TableId, ToggleData->BannerPath);
            }
        }
        ```
        

**이벤트 배너 및 타이머 관리**

- 데이터 테이블 및 서버 데이터를 기반으로 만료 타이머를 관리하며, UI에 필요한 리소스를 로딩
- 서버 시간을 기준으로 남은 시간을 계산하여 표시
- 주요 코드(일부)
    
    ```csharp
    PTPlayerDataSubsystem* PlayerData = GetWorld()->GetGameInstance()->GetSubsystem<UPTPlayerDataSubsystem>();
    
    	if (!PlayerData)
    	{
    		UE_LOG(PTLog, Error, TEXT("[PTEventBanner] PTPlayerDataSubsystem is nullptr"));
    		return;
    	}
    
    	UPTUserData_Event* UserEvent = PlayerData->GetData<UPTUserData_Event>(EUserDataType::Event);
    
    	FRequestEventData* EventData = UserEvent->FindEventData(TableID);
    	if (!EventData)
    	{
    		UE_LOG(PTLog, Error, TEXT("[PTEventBanner] RequestEventData is nullptr TableID : %s"), *TableID);
    		return;
    	}
    
    	ExpireTime = EventData->ExpireDate;
    
    	FTimespan Remaining = ExpireTime - FDateTime::Now();
    	OnUpdateRemainTimer(Remaining);
    ```
    

**사용자 인터렉션 및 RedDot 처리**

- 사용자가 이벤트 토글 버튼을 선택하면 해당 이벤트의 배너와 상세 정보를 업데이트
- RedDot 상태를 클라이언트 로컬 저장소에 저장하며, 업데이트 시 자동으로 리셋됨
- 주요 코드
    
    ```csharp
    void UPTEventToggleData::SaveRedDot()
    {
        UContentsStorage* ContentsStorage = LocalStorage->GetStorageType<UContentsStorage>(ELocalStorageType::Contents);
        if (!ContentsStorage->ContentsData.EventIDs.Contains(UniqueID))
        {
            ContentsStorage->ContentsData.EventIDs.Add(UniqueID);
            ContentsStorage->SaveData();
        }
    }
    ```


