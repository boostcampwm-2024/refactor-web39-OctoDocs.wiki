# LCP란?

LCP는 사용자가 페이지로 처음 이동한 시점을 기준으로 표시 영역에 표시되는 가장 큰 영역의 렌더링 시간이다.

LCP 값은 2.5초이하여야 우수한 환경을 제공할 수 있으며, 이미지, 비디오 썸네일 ,배경 이미지, 텍스트 블록, 기타 큰 시각적 요소들이 측정 대상이다.


![image](https://github.com/user-attachments/assets/158d1c21-2ec6-4858-a217-5d9d1739370f)

# 렌더링 지연 원인

Octodocs에서 가장 큰 영역은 바로 왼쪽상단의 워크스페이스 이름이다.

![image](https://github.com/user-attachments/assets/6d405cc7-c9f5-4b65-be40-4d707a16f86a)

![image](https://github.com/user-attachments/assets/2ab730df-6b98-430d-8907-36b923831439)

LCP의 성능에서 가장 큰 영향을 끼치는 항목을 살펴보니 ‘렌더링 지연’이 있었다.

렌더링 지연은 LCP 리소스 로드가 완료된 시점부터 LCP 요소가 완전히 렌더링 될 때까지의 차이로, 렌더링이 차단되는 경우에 타이밍이 늦춰진다.

해당 LCP 요소는 서버로부터 워크스페이스 이름을 받아 렌더링하고 있다.

데이터를 받아오고 있는 중에도 컴포넌트는 렌더링 되고, 값을 받아오고 나서야 콘텐츠가 교체되기 때문에 이 구간동안 렌더링 지연이 발생할 수 있다.

# 해결책 - Suspense

데이터를 받아오는 중에는 loading indicator를 띄웠다가, 데이터가 준비됐을 때 컴포넌트를 렌더링하면 렌더링 지연을 줄일 수 있을 것이다. 또한 콘텐츠가 중간에 교체되어야 하는 레이아웃 시프트도 줄일 수 있다.

따라서 Suspense를 통해 LCP 요소가 로드되기 전까지 화면에 대체 UI를 보여주기로 했다.

이 Suspense와 결합하여 같이 쓰면 좋은 훅으로 tanstack query의 `useSuspenseQuery`가 있다.

기존에는 `tanstack-query`의 `useQuery` 훅을 사용하여 데이터 상태 관리를 했으나, v5의 `useSuspenseQuery`를 사용하면 isError, isLoading 상태 대신 Suspense가 상태를 처리한다. 

결국 isLoading 상태동안 Suspense의 fallback UI가 렌더링되고, 데이터가 준비 됐을 때 `WorkspaceNav`가 렌더링 될 것이다.

```jsx
const { data } = useCurrentWorkspace(); // 현재 워크스페이스 정보를 불러온다.
  	
const getWorkspaceTitle = () => {
  if (data.workspace.workspaceId === "main") return "공용 워크스페이스";
  
  return data.workspace.title;
}

  return (
	//...
	<Suspense fallback={<Skeleton className="h-[24px] w-[110px]" />}> // data가 없는동안 보여주는 Skeleton fallback UI
		<WorkspaceNav title={getWorkspaceTitle()} /> // data가 있다면 렌더링
	</Suspense>
	// ...
  )
```

# 결과

LCP 요소에 Suspense 적용 전과 후, 개발 환경에서 lighthouse를 측정해보니 개선하고자 했던 LCP는 약 4.7% 빨라졌다.

또한 FCP는 5.8%, Total Blocking Time은 25%, Speed Index는 2.2% 개선되는 등 유의미한 결과를 보였다.

최종적으로 배포 환경에서는 LCP 수치가 1.3s → 0.8s 로 개선되었으며, 이는 약 38.5%가 개선된 수치이다. 

**레퍼런스**

[[Largest Contentful Paint(LCP)](https://web.dev/articles/lcp?hl=ko)](https://web.dev/articles/lcp?hl=ko)