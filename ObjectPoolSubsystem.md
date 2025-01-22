# ObjectPoolSubsystem

<aside>

Unity에서도 GC 최적화를 위한 ObjectPool을 통한 오브젝트 재사용을 하는것이 좋다.

Unreal도 GC 최적화를 위한 ObjectPool을 구현했다.

</aside>

### ObjectPool을 사용하는 이유

- 게임 내에서 다수의 Actor 및 NiagaraComponent등 생성/소멸할 때 발생하는 메모리 관리 및 성능 문제를 해결
- Unity에서 사용했던 오브젝트 풀링
    - GameObject 생성/소멸에 따른 GC 문제 해결을 위해 풀링을 사용함
    - 메모리 재활용을 위한 성능 최적화를 진행하기 위해서 사용
    - 주요 일부 코드
        
        ```csharp
         public void Init(GameObject original, int count = 5)
                {
                    Original = original;
                    Root = new GameObject().transform;
                    Root.name = $"{original.name}_Root";
        
                    pools = new Pool<GameObject>(original,
                        () =>
                        {
                            var obj = GameObject.Instantiate(original);
                            obj.transform.SetParent(Root);
                            obj.SetActive(false);
                            return obj;
                        }, true, count, count);
                }
        ```
        

### UObjectPoolSubsystem

- UPoolable_Actor와 UPoolable_NiagaraSystem을 이용해 객체를 풀링 관리
    - 주요 함수
        
        ```csharp
        UFUNCTION(BlueprintCallable)
        AActor* GetActor(TSubclassOf<AActor> ClassType);
        UFUNCTION(BlueprintCallable)
        void ReturnActor(AActor* Actor);
        
        UFUNCTION(BlueprintCallable)
        UNiagaraComponent* GetNiagaraSystem(UNiagaraSystem* NiagaraSystem, AActor* OwnerActor, bool IsActive);
        UFUNCTION(BlueprintCallable)
        void ReturnNiagaraSystem(UNiagaraComponent* NiagaraComp);
        
        ```
        
    - 내부 변수
        
        ```csharp
        private:
        	UPROPERTY()
        	TMap<UClass*, UPoolable_Actor*> ObjectPools;
        
        	UPROPERTY()
        	TObjectPtr<UPoolable_NiagaraSystem> NiagaraPools;
        ```
        
- UPoolable_Actor
    - Actor 각 엑터 단위로 풀링 관리를 하기위해서 구현
    - 주요 함수
        
        ```csharp
        AActor* UPoolable_Actor::Get(UWorld* World, bool IsActive)
        {
        	AActor* Result;
        	if (ObjectPool.IsEmpty())
        		Result = Create(World);
        	else
        		Result = ObjectPool.Pop();
        
        	if (Result&& IsActive)
        		ShowActor(Result);
        
        	return Result;
        }
        
        void UPoolable_Actor::Return(AActor* Actor)
        {
        	check(Actor);
        
        	HideActor(Actor);
        	ObjectPool.Add(Actor);
        }
        ```
        
- UPoolable_NiagaraSystem
    - NiagaraComponent를 효율적으로 관리하기 위해 구현
    - NiagaraSystem이 아닌 NiagaraComponent를 풀링해서 관리하는 이유
        - 실제 게임 내에서 파티클 효과를 재생하고 관리하기 위함
        - 다양한 NiagaraSystem을 쉽게 전환하고 적용할 수 있기 때문에 풀링을 진행
    - 주요 코드
        
        ```csharp
        UNiagaraComponent* UPoolable_NiagaraSystem::Get(UNiagaraSystem* NiagaraSystem, AActor* OwnerActor, bool IsActive)
        {
        	UNiagaraComponent* NiagaraComp = nullptr;
        	if (IsEmpty())
        		NiagaraComp = Create();
        	else
        		NiagaraComp = ObjectPool.Pop();
        
        	NiagaraComp->SetAsset(NiagaraSystem);
        	NiagaraComp->bAutoActivate = false;
        	NiagaraComp->AttachToComponent(OwnerActor->GetRootComponent(), FAttachmentTransformRules::KeepRelativeTransform);
        
        	NiagaraComp->OnSystemFinished.AddDynamic(this, &ThisClass::Return);
        
        	NiagaraComp->RegisterComponent();
        	NiagaraComp->Activate(IsActive);
        
        	return NiagaraComp;
        }
        ```