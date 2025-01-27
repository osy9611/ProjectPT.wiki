# Gameplay Ability System

<aside>

프로젝트를 진행하며 GAS 적용 내용을 정리했다.

PTGameAbility를 상속한 클래스나 일부 코드는 문서의 양이 많아지는 관계로 전체 구조만 정리했다

</aside>

### PTAbilitySystemComponent

- AbilitySpecInputPressed 와 AbilitySpecInputReleased 를 구현해 입력 이벤트시 발생 시 해당 GameAbility를 실행할 수 있도록 구현
- 각 Ability 처리는 GameplayTag를 이용해 GameAbility를 실행할 수 있도록 구현
- 주요 코드
    
    ```csharp
    void UPTAbilitySystemComponent::AbilitySpecInputPressed(FGameplayAbilitySpec& Spec)
    {
        Super::AbilitySpecInputPressed(Spec);
    
        if (Spec.IsActive())
            InvokeReplicatedEvent(EAbilityGenericReplicatedEvent::InputPressed, Spec.Handle, Spec.ActivationInfo.GetActivationPredictionKey());
    }
    
    void UPTAbilitySystemComponent::AbilitySpecInputReleased(FGameplayAbilitySpec& Spec)
    {
        Super::AbilitySpecInputPressed(Spec);
    
        if (Spec.IsActive())
            InvokeReplicatedEvent(EAbilityGenericReplicatedEvent::InputReleased, Spec.Handle, Spec.ActivationInfo.GetActivationPredictionKey());
    }
    ```
    

### PTAttributeSet

- Skill Table 및 캐릭터의 능력치 정보를 관리하기 위해서 구현
- PTCharacter_AttributeSet : 플레이어의 능력치 관리를 위함
    
    ```csharp
    void UPTCharacter_AttributeSet::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
    {
    	Super::PostGameplayEffectExecute(Data);
    
    	if (Data.EvaluatedData.Attribute == GetHealthAttribute())
    	{
    		const FPTGameplayTags& GameplayTags = FPTGameplayTags::Get();
    		UGameplayMessageSubsystem& MessageSubsystem = UGameplayMessageSubsystem::Get(this);
    
    		float HealthRatio = GetHealth()/ GetMaxHealth();
    		FUIHPMessage UIHealthMessage;
    		UIHealthMessage.HealthAmount = HealthRatio;
    
    		MessageSubsystem.BroadcastMessage(GameplayTags.UI_Event_Health, UIHealthMessage);
    	}
    }
    
    void UPTCharacter_AttributeSet::InitAttributeSet(FString RowName)
    {
    	//Character와 관련된 데이터를 입력해서 등록해주면 될거같다.
    	if (UDataManagerSubsystem* DataManager = GetWorld()->GetGameInstance()->GetSubsystem<UDataManagerSubsystem>())
    	{
    		FPlayerData PlayerData = *DataManager->FindData<FPlayerData>(RowName);
    
    		Health = PlayerData.HP;
    		MaxHealth = PlayerData.HP;
    		Skill_Default = *DataManager->FindData<FSkillData>(FString::FromInt(PlayerData.Skill_Default));
    		Skill_Q = *DataManager->FindData<FSkillData>(FString::FromInt(PlayerData.Skill_Q));
    	}
    }
    ```
    
- PTAI_AttributeSet : AI 능력치 관리를 위함
    
    ```csharp
    void UPTAI_AttributeSet::PostGameplayEffectExecute(const FGameplayEffectModCallbackData& Data)
    {
    	Super::PostGameplayEffectExecute(Data);
    
    	if (Data.EvaluatedData.Attribute == GetHealthAttribute())
    	{
    		float NowHealth = GetHealth();
    		if (NowHealth <= 0)
    		{
    			UAbilitySystemComponent* ASC = GetOwningAbilitySystemComponent();
    			if (UPTAIComponent* AIComp = UPTAIComponent::FindAIComponent(ASC->GetAvatarActor()))
    			{
    				AIComp->StartDeath();
    			}
    		}
    	}
    }
    
    void UPTAI_AttributeSet::InitAttributeSet(FString RowName)
    {
    	Super::InitAttributeSet(RowName);
    	if (UDataManagerSubsystem* DataManager = GetWorld()->GetGameInstance()->GetSubsystem<UDataManagerSubsystem>())
    	{
    		Skill_Default = *DataManager->FindData<FSkillData>("1001");
    
    		FMonsterData* MonsterData = DataManager->FindData<FMonsterData>(RowName);
    		if (MonsterData)
    		{
    			Health = MonsterData->HP;
    			MaxHealth = MonsterData->HP;
    
    			Skill_Default = *DataManager->FindData<FSkillData>(FString::FromInt(MonsterData->Skill1));
    		}
    	}
    }
    ```
    

### UPTGameplayAbility

- GameplayAbility를 처리할 때 공용적으로 사용하기 위해서 만들어진 부모 클래스
- AI, Player Character 및 Actor Component 클래스를 얻기위한 기능 구현
    
    ```csharp
    APTCharacter* UPTGameplayAbility::GetPTCharacterFromActorInfo()
    {
        return CurrentActorInfo ? Cast<APTCharacter>(CurrentActorInfo->AvatarActor.Get()) : nullptr;
    }
    
    APTAICharacter* UPTGameplayAbility::GetPTAICharacterFromActorInfo()
    {
        return CurrentActorInfo ? Cast<APTAICharacter>(CurrentActorInfo->AvatarActor.Get()) : nullptr;
    }
    
    ```
    
- GameplayAbility 실행 시 카메라 모드를 변경하기 위한 기능 구현
    
    ```csharp
    void UPTGameplayAbility::SetCameraMode(TSubclassOf<UPTCameraMode> CameraMode, bool UseFovOffset)
    {
        if (UPTHeroComponent* HeroComponent = GetPTHeroComponentFromActorInfo())
        {
            HeroComponent->SetAbilityCameraMode(CameraMode, CurrentSpecHandle, UseFovOffset);
            ActiveCameraMode = CameraMode;
        }
     }
    
    void UPTGameplayAbility::ClearCameraMode(bool UseFovOffset)
    {
        if (ActiveCameraMode)
        {
            if (UPTHeroComponent* HeroComponent = GetPTHeroComponentFromActorInfo())
            {
                HeroComponent->ClearAbilityCameraMode(CurrentSpecHandle, UseFovOffset);
            }
    
            ActiveCameraMode = nullptr;
        }
    }
    
    ```