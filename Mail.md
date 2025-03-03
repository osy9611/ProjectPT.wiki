# 우편

<aside>

해당 문서는 붕괴 스타레일의 우편 시스템을 모작한 내용을 기록한 문서이다.

</aside>

### 결과물
![bandicam2025-02-2014-12-32-628-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/de08e167-ad53-49b5-b85b-f5280df9bf9c)

**주요 기능**

- **메일 리스트 뷰**
    - 받은 메일들을 리스트 형태로 확인할 수 있으며, 메일 제목, 발신자, 수신 기간, 남은 시간, 미확인 메일에 대한 레드닷 표시 기능 제공
- **메일 상세 팝업**
    - 선택한 메일의 상세 내용(제목, 발신자, 내용, 첨부 보상 등)을 확인 가능
- **보상 수령 및 메일 삭제**
    - 메일에 포함된 보상을 수령하거나, 읽은 메일을 삭제하는 기능 구현
- **보상 팝업**
    - 보상 수령 시, 보상 내용이 UI 팝업을 통해 시각적으로 표시됨

### 분석 및 고려사항

**기능 흐름 분석**

- **메일 수신 → 상세 확인 → 보상 수령/삭제**
    - 사용자가 메일을 열람하고 필요한 작업을 직관적으로 수행할 수 있도록 전체 흐름을 단순하면서도 효과적으로 구성함

**서버 연동 미구현 상황**

- **임시 데이터 기반 구현**
    - 현재는 실제 서버와의 통신 없이, 테스트용 임시 데이터를 활용해 메일 데이터를 관리함
    - 향후 서버 연동 시, 데이터 동기화, 타임스탬프 관리, 에러 처리 등이 추가되어야 함
- **서버 요청 시나리오 반영**
    - 서버 연동 시 요청-응답 흐름을 고려하여, 클라이언트가 요청을 보낸 후 응답이 올 때까지 UI를 잠시 비활성화하는 방식을 고려함
    - 서버 응답 실패 시 UI 상태를 롤백하는 예외 처리 필요

**UI/UI 고려 사항**

- **RedDot 처리**
    - 보상을 받지 않은 메일은 레드닷 표시를 통해 미확인 메일임을 명확히 함
    - 신규 메일 도착 시 로비의 메일 UI에도 레드닷 활성화
- **메일 리스트 업데이트 최적화**
    - 전체 데이터를 매번 재생성하는 대신, 기존 데이터 업데이트, 신규 데이터 추가, 불필요한 데이터 삭제를 통해 성능 최적화

### 구현 내용

**서버 데이터 처리**

- 서버에서 데이터를 받더라도, 클라이언트는 만료된 메일을 현재 시간과 비교하여 삭제함
- 주요 코드
    
    ```csharp
    // 만료된 메일 자동 삭제 (서버 통신 전 단계에서 정리)
    MailDatas.RemoveAll([](const FMailData& MailData) {
    	return MailData.ExpireDate.GetTicks() < FDateTime::Now().GetTicks();
    	});
    ```
    

**메일 업데이트 갱신 및  레드닷 처리**

- 보상을 아직 받지 않은 메일이 있는 경우 레드닷을 활성화하도록 구현
- 주요 코드
    
    ```csharp
    void UPTPlayerDataSubsystem::UpdateMails() 
    {
        bool RedDotActive = MailDatas.ContainsByPredicate([](const FMailData& MailData) {
            return MailData.ReceivedDate.GetTicks() == 0;
        });
        UpdateContentRedDot(ERedDotType::Mail, RedDotActive);
    
        const FPTGameplayTags& GameplayTags = FPTGameplayTags::Get();
        UGameplayMessageSubsystem& MessageSubsystem = UGameplayMessageSubsystem::Get(this);
        FUIUpdateMailMessage Message;
        MessageSubsystem.BroadcastMessage(GameplayTags.UI_Event_MailUpdate, Message);
    }
    ```
    

**메일 리스트 뷰 업데이트**

- 전체 리스트를 재생성하지 않고, 기존 데이터는 업데이트하고 신규 데이터는 추가하며, 불필요한 데이터는 삭제하도록 구현
- 주요 코드(일부)
    
    ```csharp
    void UPTMailWidget::UpdateMailListView()
    {
        // 1. 메일 데이터와 기존 UI 셀을 매핑
        TArray<FMailData> MailDatas = PlayerData->GetMailDatas();
        TMap<FString, UPTMailCellData*> ExistingMailMap = MapExistingCells(MailListView->GetListItems());
    
        // 2. 신규, 업데이트, 삭제 로직
        TArray<UObject*> UpdateMailList;
        for (const FMailData& MailData : MailDatas)
        {
            if (ExistingMailMap.Contains(MailData.Pid))
            {
                UPTMailCellData* Cell = ExistingMailMap[MailData.Pid];
                Cell->SetData(MailData, Cell->OnClickCallback);
                UpdateMailList.Add(Cell);
                ExistingMailMap.Remove(MailData.Pid);
            }
            else
            {
                UPTMailCellData* NewCell = NewObject<UPTMailCellData>(this);
                NewCell->SetData(MailData, [this](FString Pid) { SelectMailData(Pid); });
                UpdateMailList.Add(NewCell);
            }
        }
        // 3. 삭제: 남은 기존 셀 제거
        for (auto& Entry : ExistingMailMap)
        {
            MailListView->RemoveItem(Entry.Value);
        }
        
        // 4. 리스트 및 상세 팝업 업데이트
        MailListView->SetListItems(UpdateMailList);
        UpdateVisibleMailCells();
        UpdateMailDetailPopup(MailDatas);
    }
    ```
    

**메일 삭제 및 보상 처리**

- 클라이언트에서 보상을 받은 메일 또는 만료된 메일인지 검증한 후, 삭제 요청을 수행
- 현재 프로젝트에서는 서버가 없기 때문에 임시로 클라이언트에서 삭제하는 방식을 적용
- 향후, 서버가 추가되면, 서버 응답을 받은 후 실제 삭제가 이루어지는 방식으로 변경될 예정
- 주요 코드
    
    ```csharp
    void UPTPlayerDataSubsystem::RequestDeleteMail(FGameplayTag InChannel, const FDeleteMailMessage& InMessage)
    {
    	TArray<FMailData> RemoveMails = MailDatas.FilterByPredicate([InMessage](const FMailData& MailData)
    		{
    			bool CanRemove = MailData.ReceivedDate.GetTicks() > 0 || MailData.ExpireDate.GetTicks() < FDateTime::Now().GetTicks();
    			return CanRemove && InMessage.Pids.Contains(MailData.Pid);
    		});
    
    	if (!RemoveMails.IsEmpty())
    	{
    		//해당 부분은 서버가 있다면 서버에서 받은 데이터 처리를 하고 UpdateMails()를 호출한다.
    		MailDatas.RemoveAll([InMessage](const FMailData& MailData)
    			{
    				bool CanRemove = MailData.ReceivedDate.GetTicks() > 0 || MailData.ExpireDate.GetTicks() < FDateTime::Now().GetTicks();
    				return CanRemove && InMessage.Pids.Contains(MailData.Pid);
    			});
    		UpdateMails();
    	}
    }
    
    ```
    

**메일 보상**

- 보상 미 수령 메일에 대해 클라이언트에서 보상 요청을 처리하고, UI 팝업을 통해 보상 내역을 표시
- 주요 코드
    
    ```csharp
    void UPTPlayerDataSubsystem::RequestReceiveReward(FGameplayTag InChannel, const FRecieveRewardMessage& InMessage)
    {
        UE_LOG(PTLog, Error, TEXT("[PTPlayerDataSubsystem] RequestReceiveReward"));
    
        if (InMessage.Pids.IsEmpty())
            return;
    
        TArray<FMailData> MergeRewardDatas;
        FDateTime CurrentTime = FDateTime::Now();
        for (const FString& Pid : InMessage.Pids)
        {
            FMailData* MailData = MailDatas.FindByPredicate([Pid](const FMailData& MailData)
            {
                return MailData.Pid == Pid;
            });
    
            if (!MailData)
                continue;
    
            MailData->ReceivedDate = CurrentTime;
            MergeRewardDatas.Add(*MailData);
        }
    
        if (!MergeRewardDatas.IsEmpty())
        {
            TArray<FItemReward> ItemRewards = MergeRewardData(MergeRewardDatas);
            UPTUIManagerSubsystem* UIManager = GetWorld()->GetGameInstance()->GetSubsystem<UPTUIManagerSubsystem>();
            UIManager->ShowItemRewardPopup(ItemRewards);
        }
    
        UpdateMails();
    }
    ```