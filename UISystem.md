# UISystem

<aside>

Project PT를 진행하면서 기존 Unity에서 사용했던 UI 관리 방식을 일부 변경하여 적용했다.
관련 문서는 Unity에서 사용했던 UI 관리 방식과, Unreal에서 새롭게 적용한 방식을 기록하였다.

</aside>

### Unity의 UISystem

- UI 타입 구분
    - System : 게임 시스템 UI 관련 타입
    - Dynamic : 동적으로 생성되는 UI, Stack으로 추적되지 않음
    - Static : 정적 UI, 최근 활성화된 UI를 Stack으로 관리
- UIManager
    - UI 생성 및 관리 담당
    - Static UI의 경우 Stack을 활용해 이전 UI 상태를 추적
    - CreateWidget, FindWidget을 통해 UI 검색 및 생성 기능 제공

### Unreal의 UISystem

- UIManagerSubsystem
    - UI의 전반적인 관리를 담당하는 서브시스템
    - 플레이어 추가/제거시 UI 데이터 초기화
    - CreateLayerWidget()을 통해 차상위 UI인 CommonUserWidgetBase를 생성
        - 주요 코드
            
            ```csharp
            void UUIManagerSubsystem::CreateLayoutWidget(UCommonLocalPlayer* LocalPlayer)
            {
            	if (!LocalPlayer)
            	{
            		UE_LOG(LogTemp, Error, TEXT("[UIManageSubsystem]This PlayerController is Nullptr"));
            		return;
            	}
            
            	if (CurrentWidgetClass == nullptr)
            	{
            		TSubclassOf<UCommonUserWidgetBase> WidgetClass = DefualtWidget.LoadSynchronous();
            		RegisterWidget(WidgetClass);
            	}
            
            	check(CurrentWidgetClass);
            	TSubclassOf<UCommonUserWidgetBase> WidgetBase = CurrentWidgetClass;
            
            	if (APlayerController* PlayerController = LocalPlayer->GetPlayerController(GetWorld()))
            	{
            		if (UCommonUserWidgetBase* NewWidgetBase = CreateWidget<UCommonUserWidgetBase>(PlayerController, CurrentWidgetClass))
            		{
            			CurrentWidget = NewWidgetBase;
            			AddToLayoutViewport(LocalPlayer);
            		}
            	}
            }
            
            void UUIManagerSubsystem::RemoveLayoutFromViewport()
            {
            	check(CurrentWidget);
            	//UCommonUserWidget의 SlateWidget을 가져와서 Parent와 연결고리를 끊어 놓는다.
            	TWeakPtr<SWidget> LayoutSlateWidget = CurrentWidget->GetCachedWidget();
            	if (LayoutSlateWidget.IsValid())
            	{
            		CurrentWidget->RemoveFromParent();
            	}
            }
            ```
            
- CommonUserWidgetBase
    - UI 계층을 관리하는 최상위 UI 컨테이너
    - GameplayTag를 기반으로 UI Layer를 등록 및 검색
    - Static, Dynamic, System UI의 3가지 Layer로 관리
    - GameplayTag 기반 UI 계층 구조
        
        ```csharp
        UI Layer
        ├── System UI (GameplayTag: UI.System)
        │   ├── 알림 메시지
        │   ├── 팝업 창
        │   └── 튜토리얼 UI
        ├── Static UI (GameplayTag: UI.Static)
        │   ├── 메인 로비 UI
        │   ├── 설정 창
        │   └── 캐릭터 상태창
        └── Dynamic UI (GameplayTag: UI.Dynamic)
            ├── 인벤토리 UI
            ├── 퀘스트 UI
            └── 아이템 정보창
        ```
        
    - 주요 코드
        
        ```csharp
        
        void UCommonUserWidgetBase::RegisterLayer(FGameplayTag LayerTag, UCommonActivatableWidgetContainerBase* LayerWidget)
        {
            if (!IsDesignTime()) // 에디터 디자인 타임에서는 실행 X
            {
                LayerWidget->SetTransitionDuration(0.0);
                Layers.Add(LayerTag, LayerWidget);
            }
        }
        ```
        
- UCommonActivatableWidgetBase
    - UI 위젯을 동적으로 생성하고 캐싱하여 UI 재사용이 가능하도록 구현
        - 주요 코드
            
            ```csharp
            UUserWidget* UCommonActivatableWidgetBase::CreateWidgetClass(TSubclassOf<UUserWidget> WidgetClass, bool AutoActive)
            {
            	if (!WidgetClass)
            	{
            		UE_LOG(LogTemp, Error, TEXT("[UCommonActivatableWidgetBase] This Widget Class Is nullptr"));
            		return nullptr;
            	}
            
            	FUserWidgetData* Widget = GetWidgetData(WidgetClass);
            	if (Widget)
            	{
            		if (AutoActive)
            			Widget->SetActiveWidget(true);
            		return Widget->GetWidget();
            	}
            
            	//Create Widget
            	FUserWidgetData NewWidgetData = FUserWidgetData::CreateWidgetData(this, WidgetClass);
            	if (AutoActive)
            	{
            		NewWidgetData.SetActiveWidget(true);
            	}
            
            	//Add CacheWidgets
            	FName WidgetClassName = WidgetClass.Get()->GetDefaultObjectName();
            	CacheWidgets.Add(NewWidgetData);
            
            	return NewWidgetData.GetWidget();
            }
            ```
            
    - UCommonActivatableWidgetBase가 비활성화 되면 UCommonActivatableWidgetBase에서 관리되고있는 위젯 UI를 비활성화되기 전 보였던 위젯을 저장할 수 있도록 구현
        - 주요 코드
            
            ```csharp
            void UCommonActivatableWidgetBase::NativeOnActivated()
            {
            	Super::NativeOnActivated();
            
            	if (!PrevVisibleWidgets.IsEmpty())
            	{
            		for (FUserWidgetData& WidgetInfo : PrevVisibleWidgets)
            		{
            			WidgetInfo.SetActiveWidget(true);
            		}
            
            		PrevVisibleWidgets.Empty();
            	}
            }
            
            void UCommonActivatableWidgetBase::NativeOnDeactivated()
            {
            	Super::NativeOnDeactivated();
            
            	if (!CacheWidgets.IsEmpty())
            	{
            		for (FUserWidgetData& WidgetInfo : CacheWidgets)
            		{
            			if (WidgetInfo.IsActivated())
            			{
            				PrevVisibleWidgets.Add(WidgetInfo);
            				WidgetInfo.SetActiveWidget(false);
            			}
            		}
            	}
            }
            ```