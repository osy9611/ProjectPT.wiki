# SoundSubSystem

### SoundSubsystem

**Unity의 SoundManager 간단 정리**

- Unity에서는 SoundManager를 구현해서 사운드 재생 및 리소스 관리를 위해서 작성했다.
- 중앙에서 사운드 제어를 통해 유지보수를 용이하기 위해서 사용했다.
- 일부 코드
    
    ```csharp
    public void Play(AudioClip clip, eSound type = eSound.FX, float pitch = 1.0f)
    {
        if (clip == null)
            return;
    
        if (type == eSound.Bgm)
        {
            AudioSource audioSource = audioSources[(int)eSound.Bgm];
            if (audioSource.isPlaying)
                audioSource.Stop();
    
            audioSource.pitch = pitch;
            audioSource.clip = clip;
            audioSource.Play();
        }
        else
        {
            AudioSource audioSource = audioSources[(int)type];
            audioSource.pitch = pitch;
            audioSource.PlayOneShot(clip);
        }
    }
    ```
    

**Unreal에서 구현한 SoundSubsystem**

- Unreal에서도 SoundSubsystem을 구현해서 하나의 Subsystem에서 사운드를 제어했다.
- Unity SoundManager에서는 각 타입에 따라 사운드를 재생하였다. 이번 프로젝트에서도 이와 동일하게 구현을 진행함
    - BGM : 게임의 배경음을 제어하기 위한 타입
    - SFX : 사운드 특수 효과를 제어하기 위한 타입
    - Voice : 캐릭터 목소리 사운드를 제어하기 위한 타입
- Unreal에서는 각 씬이 전환되면 AudioComponent에 전환된 World를 등록 해줘야한다.
    - Unreal은 World 단위로 오디오 컴포넌트가 관리되기 때문에 
    다음 씬으로 넘어갈때 AudioComponent에 World를 재 등록해주는 로직을 구현했다.
        
        ```csharp
        void UPTAudioSubsystem::RegisterData()
        {
        	int32 MaxCount = static_cast<int32>(ESoundType::Max);
        	for (int32 i = 0; i < MaxCount; ++i)
        	{
        		ESoundType SoundType = static_cast<ESoundType>(i);
        		UAudioComponent* AudioComponent = GetAudioComponent(SoundType);
        		if (!AudioComponent)
        		{
        			AudioComponent = NewObject<UAudioComponent>(this);
        			AudioComponents.Add(SoundType, AudioComponent);
        		}
        
        		if (SoundType == ESoundType::BGM)
        		{
        			AudioComponent->bAutoActivate = true;
        		}
        		AudioComponent->RegisterComponentWithWorld(GetWorld());
        		//AudioComponent->RegisterComponent();
        	}
        }
        void UPTAudioSubsystem::UnRegisterData()
        {
        	int32 MaxCount = static_cast<int32>(ESoundType::Max);
        
        	for (int32 i = 0; i < MaxCount; ++i)
        	{
        		ESoundType SoundType = static_cast<ESoundType>(i);
        		UAudioComponent* AudioComponent = GetAudioComponent(SoundType);
        		if (!AudioComponent)
        		{
        			continue;
        		}
        		AudioComponent->UnregisterComponent();
        	}
        }
        ```
        
- 각 사운드 타입에 따라 AssetManager에서 리소스를 비동기로 로드해서 2D, 3D 사운드를 재생할 수 있도록 구현
    
    ```csharp
    void UPTAudioSubsystem::PlaySound3D_ByPath(ESoundType Type, const FSoftObjectPath& BGMPath, FVector Location)
    {
    	if (UAudioComponent* AudioComponent = GetAudioComponent(Type))
    	{
    		UPTAssetManager& AssetManager = UPTAssetManager::Get();
    		AssetManager.AsynchronusLoadAsset(BGMPath, [&, AudioComponent](UObject* result)
    			{
    				if (USoundBase* Sound = Cast<USoundBase>(result))
    				{
    					AudioComponent->SetSound(Sound);
    					AudioComponent->SetWorldLocation(Location);
    					AudioComponent->Play();
    				}
    			});
    	}
    }
    
    void UPTAudioSubsystem::PlaySound2D_ByPath(ESoundType Type, const FSoftObjectPath& Path)
    {
    	if (UAudioComponent* AudioComponent = GetAudioComponent(Type))
    	{
    		UPTAssetManager& AssetManager = UPTAssetManager::Get();
    		AssetManager.AsynchronusLoadAsset(Path, [&, AudioComponent](UObject* result)
    			{
    				if (USoundBase* Sound = Cast<USoundBase>(result))
    				{
    					AudioComponent->SetSound(Sound);
    					AudioComponent->Play();
    				}
    			});
    	}
    }
    ```