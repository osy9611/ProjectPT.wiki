<aside>

Unreal Lyra Experience를 분석하고 적용해본 내용을 기록하기 위해서 작성함

</aside>

### Experience란?

- 다양한 게임 모드를 지원하기 위해 라이라에서 도입된 시스템
- FPS, AOS 형식으로 게임 플레이 방식이 다른 컨텐츠를 실행할 때 GameMode에서는 현재 플레이에 데이터만을 로드해 적용하는 방식을 사용한다.

### 전반적인 과정

> 해당 프로젝트에서 적용했던 부분을 좀 더 정리하였다.
> 

**GameModeBase**

- GameModeBase 의 InitGame이 호출되면 한 프레임 뒤에 Experience에 대한 로드를 진행한다.
    - 한 프레임 뒤에 Experience에 대한 로드를 하는 이유는 아직 GameInstance를 통해, 초기화 작업이 진행되므로, 현 프레임에서는 로드 작업을 안전하게 할 수 없기 때문
        
        ```csharp
        void APTGameModeBase::InitGame(const FString& MapName, const FString& Options, FString& ErrorMessage)
        {
        	Super::InitGame(MapName, Options, ErrorMessage);
        
        	//아직 GameInstance를 통해, 초기화 작업이 진행되므로, 현 프레임에서는 Experience 처리를 진행할 수 없다
        	// - 이를 처리하기 위해, 한프레임 뒤에 이벤트를 받아 처리를 이어서 진행한다.
        	GetWorld()->GetTimerManager().SetTimerForNextTick(this, &ThisClass::HandleMatchAssignmentIfNotExceptingOne);
        }
        ```
        
- HandleMatchAssignmentIfNotExceptingOne
    - 씬 또는 레벨이 시작될 때 전달받은 OptionString을 기반으로 DataAsset에 관련된 PrimaryAssetId을 호출한다.
    - ProjectPT에서는 게임에 관련된 데이터 테이블을 로드한다.
    
    ```csharp
    void APTGameModeBase::HandleMatchAssignmentIfNotExceptingOne()
    {
    	FPrimaryAssetId ExperienceId;
    
    	UWorld* World = GetWorld();
    
    	if (!ExperienceId.IsValid() && UGameplayStatics::HasOption(OptionsString, TEXT("Experience")))
    	{
    		//Experience의 Value를 가져와서, PrimaryAssetId를 생성해준다
    		const FString ExperienceFromOptions = UGameplayStatics::ParseOption(OptionsString, TEXT("Experience"));
    		ExperienceId = FPrimaryAssetId(FPrimaryAssetType(UPTExperienceDefinition::StaticClass()->GetFName()), FName(*ExperienceFromOptions));
    	}
    
    	if (!ExperienceId.IsValid())
    		ExperienceId = FPrimaryAssetId(FPrimaryAssetType("PTExperienceDefinition"), FName("BP_PTDefaultExperience"));
    
    	if (UDataManagerSubsystem* DataManager = GetGameInstance()->GetSubsystem<UDataManagerSubsystem>())
    	{
    		DataManager->LoadAllData();
    	}
    
    	OnMatchAssignmentGiven(ExperienceId);
    }
    ```
    
- OnExperienceLoaded
    - Experience의 데이터 로드가 완료가 되었다면 데이터를 기반으로 초기 설정을 진행한다.
    - ProjectPT에서는 UI, AI Actor에 대한 데이터가 Experience 데이터에 들어가있기 때문에 로드가 완료 되었다면 AI 및 UI Widget을 해당 부분에서 생성하도록 구현했다.
        
        ```csharp
        void APTGameModeBase::OnExperienceLoaded(const UPTExperienceDefinition* CurrentExperience)
        {
        	if (CurrentExperience->DefaultWidgetData)
        	{
        		const_cast<UPTExperienceDefinition*>(CurrentExperience)->RegisterWidgetData(GetWorld());
        	}
        
        	if (CurrentExperience->AIPawnData)
        	{
        		if (UPTObjectSubsystem* ObjectSubSystem = GetWorld()->GetSubsystem<UPTObjectSubsystem>())
        		{
        			FGameplayTag GameplayTag = UGameplayTagsManager::Get().RequestGameplayTag(FName(TEXT("Spawn.Monster")));
        			ObjectSubSystem->SpawnAIActor(CurrentExperience->AIPawnData.Get(), GameplayTag, TEXT("AI"));
        		}
        	}
        
        	for (FConstPlayerControllerIterator Iterator = GetWorld()->GetPlayerControllerIterator(); Iterator; ++Iterator)
        	{
        		APlayerController* PC = Cast<APlayerController>(*Iterator);
        
        		if (PC && PC->GetPawn() == nullptr)
        		{
        			//RestartPlayer는 내부적으로 플레이어 컨트롤러를 재시작해주는것만 있는게 아니다.
        			//Pawn이 없으면 내부적으로 폰을 가져와 스폰을 해주는 것까지 해준다.
        			if (PlayerCanRestart(PC))
        				RestartPlayer(PC);
        		}
        	}
        
        	if (UPTAudioSubsystem* AudioSubSystem = GetGameInstance()->GetSubsystem<UPTAudioSubsystem>())
        	{
        		AudioSubSystem->RegisterData();
        		AudioSubSystem->PlaySoundAfterSceneLoading();
        	}
        }
        ```
        

**PTExperienceManageComponent**

- 실질적인 Experience로드를 처리하는 부분
- StartExperienceLoad
    - Experience를 비동기로 처리하고 완료 되었다면 OnExperienceLoadComplete를 호출한다.
- 로드가 완료되었다면 OnExperienceLoaded 델리게이트에 등록한 함수를 호출한다.
    - 게임 모드에서 Experience 데이터를 로드하는 과정은 비동기 적으로 이루어진다.
    비동기로 로드가 된다는 것은 정확한 완료 시점을 예측하기 어렵기 때문에 델리게이트에 관련 로직을 등록함

**PTCommonSessionSubsystem**

- 기존의 Lyra에서는 GameFeature와 ExperienceDefinition을 이용해 각 씬을 갱신하거나 Experience를 관리한다.
- 해당 프로젝트에서도 GameFeature를 이용하는 것이 좋지만 Experinece 방식을 좀 더 이해하기 위해서 CommonSessionSubsystem을 구현했다.
- MoveSessionByTableID
    - 씬에 관련된 데이터 테이블을 기반으로 씬이동을 진행한다.
        
        ```csharp
        void UPTCommonSessionSubsystem::MoveSessionByTableID(int32 TableNo)
        {
        	if (UDataManagerSubsystem* DataManager = GetGameInstance()->GetSubsystem<UDataManagerSubsystem>())
        	{
        		FSceneData* SceneData = DataManager->FindData<FSceneData>(FString::FromInt(TableNo));
        		if (!SceneData)
        		{
        			UE_LOG(PTLog, Error, TEXT("[PTCommonSessionSubSystem] This SceneData Is nullptr TableNo %s"), *FString::FromInt(TableNo));
        			return;
        		}
        
        		if (UPTAudioSubsystem* AudioComponent = GetGameInstance()->GetSubsystem<UPTAudioSubsystem>())
        		{
        			AudioComponent->UnRegisterData();
        			AudioComponent->RegisterPlaySoundAfterSceneLoading(SceneData->BGMPath);
        		}
        
        		UPTAssetManager& AssetManager = UPTAssetManager::Get();
        		AssetManager.AsynchronusLoadAsset(SceneData->DataPath, [&](UObject* result)
        			{
        				if (UPTSceneData* SceneData = Cast<UPTSceneData>(result))
        				{
        					UMoveSessionData* MoveSessionData = SceneData->CreateMoveSessionData();
        
        					if (MoveSessionData)
        					{
        						GetWorld()->ServerTravel(MoveSessionData->CreateURL());
        					}
        				}
        			});
        	}
        }
        ```