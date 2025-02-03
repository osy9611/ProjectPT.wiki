# GameFeature

<aside>

UE 5.0 의 GameFeature 시스템을 ProjectPT에서 적용한 내용을 정리했다.

</aside>

### GameFeature란?

- 게임의 기능을 모듈화하여 독립적으로 로드/언로드할 수 있도록 지원하는 시스템
- 특징
    - 확장성
        - DLC, 이벤트 컨텐츠, 모드 시스템 등에 활용이 가능
    - 독립성
        - 특정 기능을 게임 코드와 분리하여 유지보수 용이
        - 예) Table Load, AI 스폰 등
    - 네트워크 지원
        - 네트워크 환경에서도 활용 가능

### Project PT에는 어떻게 적용을 했는가?

> 기존에는 Experience가 로드되면 UI, 데이터 로딩, AI 스폰 등을 관리하였다.
만약에 추가되는 기능이 늘어나게 되면 설정을 독립적으로 해야하기 때문에 GameFeature를 Experience와 연동하여 작업을 진행했다.
> 
- Experience와의 연동
    - OnExperienceLoadComplete
        - Experience 데이터를 기반으로 GameFeature Plugin URL을 로드함
        - 각 플러그인이 활성화되면 OnExperienceFullLoadCompleted 호출
    - OnExperienceFullLoadCompleted
        - 모든 GameFeature Plugin이 로드되면 Experience에 등록된 Action을 실행함
    - 주요 코드
    
    ```csharp
    void UPTExperienceManagerComponent::OnExperienceLoadComplete()
    {
        check(LoadState == EPTExperienceLoadState::Loading);
        check(CurrentExperience);
    
        GameFeaturePluginURLs.Reset();
    
        auto CollectGameFeaturePluginURLs = [This = this](const UPrimaryDataAsset* Context, const TArray<FString>& FeaturePluginList)
        {
            for (const FString& PluginName : FeaturePluginList)
            {
                FString PluginURL;
                if (UGameFeaturesSubsystem::Get().GetPluginURLByName(PluginName, PluginURL))
                {
                    This->GameFeaturePluginURLs.AddUnique(PluginURL);
                }
            }
        };
    
        CollectGameFeaturePluginURLs(CurrentExperience, CurrentExperience->GameFeaturesToEnable);
    
        NumGameFeaturePluginsLoading = GameFeaturePluginURLs.Num();
        if (NumGameFeaturePluginsLoading)
        {
            LoadState = EPTExperienceLoadState::LoadingGameFeatures;
            for (const FString& PluginURL : GameFeaturePluginURLs)
            {
                UGameFeaturesSubsystem::Get().LoadAndActivateGameFeaturePlugin(
                    PluginURL, FGameFeaturePluginLoadComplete::CreateUObject(this, &ThisClass::OnGameFeaturePluginLoadComplete));
            }
        }
        else
        {
            OnExperienceFullLoadCompleted();
        }
    }
    ```
    
- **GameFeatureActions**
    
    > GameFeature의 핵심 기능을 GameFeatureAction을 통해 실행하도록 설계했다.
    > 
    - GameFeatureAction의 역할
        - 기본적으로 GameFeatureAction_WorldActionBase를 상속하여 사용한다.
        - GameFeature가 활성화되면 AddToWorld를 호출하여 해당 기능을 실행
    - GameFeatureAction 활용 내용
        - GameFeatureAction_AddWidgets
            - GameFeature가 활성화될 때 UIManagerSubsystem을 활용하여 위젯을 동적으로 추가
                
                ```csharp
                void UGameFeatureAction_AddWidgets::AddWidgets(UWorld* World)
                {
                	UPTUIManagerSubsystem* UIManagerSubsystem = World->GetGameInstance()->GetSubsystem<UPTUIManagerSubsystem>();
                	if (!UIManagerSubsystem)
                	{
                		UE_LOG(PTLog, Log, TEXT("[GameFeatureAction_AddWidgets] UPTUIManagerSubsystem Is nullptr"));
                		return;
                	}
                
                	for (const FWidgetData Widget : Widgets)
                	{
                		UIManagerSubsystem->CreateWidgetClass<UPTActivatableWidget>(Widget.AddWidgetType, Widget.ActiveWidget);
                	}
                
                	UE_LOG(PTLog, Log, TEXT("[GameFeatureAction_AddWidgets] Complete RegisterWidget!!"));
                }
                ```
                
        - GameFeatureAction_TableLoad
            - GameFeature가 활성화되면 필요한 테이블 데이터를 동적으로 로드
            - 게임 내 주요 데이터를 효율적으로 관리할 수 있도록 설계
                
                ```csharp
                void UGameFeatureAction_TableLoad::LoadTableData(UWorld* World)
                {
                	if (UDataManagerSubsystem* DataManager = World->GetGameInstance()->GetSubsystem<UDataManagerSubsystem>())
                	{
                		if (!DataManager->IsTableDataLoaded())
                		{
                			UE_LOG(PTLog, Log, TEXT("[GameFeatureAction_TableLoad] Load Table Data"));
                			DataManager->LoadAllData();
                		}
                		else
                		{
                			UE_LOG(PTLog, Log, TEXT("[GameFeatureAction_TableLoad] ReLoad Table Data"));
                			DataManager->ReloadAllData();
                		}
                		
                	}
                }
                ```
                
        - GameFeatureAction_SpawnAI
            - 몬스터, NPC 등 다양한 AI를 GameFeature 단위로 로드 할 수 있도록 구현
                
                ```csharp
                void UGameFeatureAction_SpawnAI::SpawnAI(UWorld* World)
                {
                	if (!AIPawnData)
                	{
                		return;
                	}
                
                	if (UPTObjectSubsystem* ObjectSubsystem = World->GetSubsystem<UPTObjectSubsystem>())
                	{
                		FGameplayTag GameplayTag = UGameplayTagsManager::Get().RequestGameplayTag(FName(TEXT("Spawn.Monster")));
                		ObjectSubsystem->SpawnAIActor(AIPawnData.Get(), GameplayTag, TEXT("AI"));
                	}
                }
                
                ```