# AI 기능 구체화 (RAG)

LLM 모델이 해당 workspace 내부의 문서 정보를 활용하여 사용자가 원하는 질의에 자연어로 답변을 한다.

“회의했던 내용을 요약해줘” → “오늘은 AI 기능 구체화에 대한 회의를 진행했습니다”

1. **“회의했던 내용을 요약해줘” 질의**
2. **LLM 모델은 octodocs 내부 데이터베이스에서 “회의”와 관련된 문서를 검색**
3. **검색한 문서를 바탕으로 사용자의 요청에 대한 응답 생성**
4. **결론적으로 회의에 대한 문서를 요약해서 자연어로 제공한다.**

![image (40)](https://github.com/user-attachments/assets/4c906918-74a0-4d5f-b143-31bdab34ef8c)

노션 예시

⇒ 1개의 질문만 제공

이전 질문 내역을 저장하지 않는다.

## 검색 컴포넌트를 어디에 넣을까?

1. 공유 버튼처럼 분리
    
    ⇒ 고민할 요소가 많을 것 같다.
    
    ⇒ 부수적인 추가 정보를 넣기 용이
    
2. 페이지 리스트에 추가
    
    ⇒ 
    
![image (41)](https://github.com/user-attachments/assets/68622414-2aad-438c-8230-9b88bdcf2aef)

    <aside>
    
    - 일반 검색(key word)
        
        ⇒ 제목, 본문 포함 검색
        
        ⇒ 본문에 키워드가 포함될 시, 일부 발췌
        
    - AI 검색
        
        ⇒ 입력(ex 회의에 관련한 내용을 요약해줘)
        
        ⇒ 특정 페이지 x, 입력에 대한 결과를 글로 반환
        
        % 결과의 출처 페이지도 함께 제공하면 좋을 것 같은데 고민
        
    </aside>
    
    일반 검색과 AI 검색 컴포넌트 분리
    
3. 일반 검색은 프론트에서?
    
    **기존 코드**
    
    ```tsx
      useEffect(() => {
        if (!canvas.provider) return;
        const nodesMap = canvas.provider.doc.getMap("nodes");
    
        const initializePages = () => {
          const yNodes = Array.from(nodesMap.values()) as Node[];
          const data = yNodes.map((yNode) => yNode.data) as NoteNodeData[];
          setPages(data);
        };
    
        initializePages();
    
        nodesMap.observe(() => {
          initializePages();
        });
    
        return () => {
          nodesMap.unobserve(initializePages);
        };
      }, [canvas.provider]);
    ```
    
4. 검색 버튼 / 바로 검색
    
    일반은 x 버튼
    
    AI는 버튼
    

https://velog.io/@hamham/%EB%A6%AC%EC%95%A1%ED%8A%B8%EB%A1%9C-%EA%B2%80%EC%83%89-%EA%B8%B0%EB%8A%A5-%EB%A7%8C%EB%93%A4%EA%B8%B0

<aside>

1. 컴포넌트 위치
2. 검색 트리거(바로/버튼클릭)
3. yjs 적용(실시간 변경)
</aside>