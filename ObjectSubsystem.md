# ObjectSubsystem

<aside>

Unity 프로젝트를 작업할때 ObjectManager를 따로 구현해서 만들었다.
이번 프로젝트에서도 Object를 관리하는 Subsystem을 적용한 내용을 기록했다.

</aside>

### ObjectSubSystem을 구현한 이유

- Unity에서의 ObjectManager 구현이유
    - 몬스터와 캐릭터 데미지 계산 및 몬스터 AI 오브젝트 생성을 위해 구현.
    - 서버에서 받은 데미지 결과 값 및 상태 변경을 빠르게 접근하기 위해 사용.
- Unreal에서의 ObjectSubsystem 구현 이유
    - GAS를 통한 데미지 처리, AI 생성 및 관리를 일원화하여 프로젝트의 최적화를 달성

### UPTObjectSubsystem

- AI Spawn 관리
    - 주요 함수
        
        ```csharp
        TArray<APTPlayerStart*> PlayerStartList = GetPlayerStartList(GameplayTag);
        for (APTPlayerStart* PTPlayerStart : PlayerStartList)
        {
        	APawn* Pawn = SpawnActor(PawnData->PawnClass, PTPlayerStart->GetActorTransform(), nullptr);
        
        	if (Pawn)
        	{
        		if (UPTAIComponent* AIComponent = UPTAIComponent::FindAIComponent(Pawn))
        		{
        			AIComponent->RegisterPTPlayerStart(PTPlayerStart);
        			AIComponent->SetMonsterID(PTPlayerStart->TableId);
        		}
        
        		if (UPTPawnExtensionComponent* PawnExtComp = UPTPawnExtensionComponent::FindPawnExtensionComponent(Pawn))
        		{
        			PawnExtComp->SetPawnData(PawnData);
        			PawnExtComp->SetPlayerInputComponent();
        		}
        	}
        ```
        
- Object Damage 처리
    - GameplayAbilityTargetData를 활용한 두 가지 데미지 처리 방식
        - ActorArray : 폭발 데미지 처리
        - SingleTargetHit : 단일 대상 데미지 처리
    - 주요 코드
        
        ```csharp
        if (Data->GetScriptStruct()->IsChildOf(FGameplayAbilityTargetData_ActorArray::StaticStruct()))
        {
        	if (const FGameplayAbilityTargetData_ActorArray* ActorArrayData = static_cast<FGameplayAbilityTargetData_ActorArray*>(Data.Get()))
        	{
        		if (ActorArrayData->TargetActorArray.IsEmpty())
        			continue;
        
        		for (TWeakObjectPtr<AActor> Actor : ActorArrayData->TargetActorArray)
        		{
        			if (!Actor.IsValid())
        				continue;
        
        			if (Actor.Get())
        			{
        				ApplyDamage(OwnerASC, Actor.Get(), Damage);
        			}
        		}
        	}
        }
        
        if (Data->GetScriptStruct()->IsChildOf(FGameplayAbilityTargetData_SingleTargetHit::StaticStruct()))
        {
        	if (const FGameplayAbilityTargetData_SingleTargetHit* SingleTargetHitData = static_cast<FGameplayAbilityTargetData_SingleTargetHit*>(Data.Get()))
        	{
        		if (!Data->HasHitResult())
        			continue;
        		if (const FHitResult* HitResult = Data->GetHitResult())
        		{
        			ApplyDamage(OwnerASC, HitResult->GetActor(), Damage);
        		}
        	}
        }
        ```