# Event

<aside>

해당 문서는 붕괴 스타레일의 이벤트 콘텐츠를 모작한 내용을 기록한 문서이다.

</aside>

### 결과물
<table>
  <tr>
    <td align="center">
      <strong>EventPage</strong><br>
      <img src="https://github.com/user-attachments/assets/5df4f67d-9a0f-4b9f-8fdb-1de4435dd548" width="100%" alt="EventPage GIF">
    </td>
    <td align="center">
      <strong>특정 조건 이벤트 해금 시</strong><br>
      <img src="https://github.com/user-attachments/assets/9b02b55b-e05e-41fc-bd9d-e1a9325d688a" width="80%" height="80%" alt="ConentsOpen GIF">
    </td>
  </tr>
</table>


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
    - 이벤트 토글 버튼은 그룹 내에서 하나만 활성화되도록 설계하여, 사용자가 선택한 이벤트의 배너와 보상 정보가 직관적으로 표시되도록 구성
- **실시간 남은 시간 표시**
    - 타이머를 활용하여 남은 시간을 실시간으로 표시하여, 이벤트가 만료되면 자동으로 UI를 갱신
- **RedDot 알림**
    - 로컬 저장소에서 이벤트 확인 여부를 유지하여, 불필요한 서버 요청을 방지하고 성능 최적화

**서버 연동 및 확장성**

- **임시 데이터 기반 구현**
    - 현재는 서버 없이 임시 데이터를 활용하여 이벤트를 관리하지만, 향후 서버 연동 시 데이터를 동기화하고 만료된 이벤트를 필터링하는 기능 추가 가능
- **이벤트 시스템 모듈화**
    - 이벤트 UI(토글, 배너), 타이머, 보상 처리 기능을 각각의 모듈로 분리하여 새로운 이벤트 유형을 추가할 때 코드 수정이 최소화될 수 있도록 설계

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