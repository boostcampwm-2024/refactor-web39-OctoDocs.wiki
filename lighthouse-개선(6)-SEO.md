# SEO

SEO(Search Engine Optimization, 검색 엔진 최적화)는 **사이트나 웹페이지를 검색 엔진에서 더 잘 찾을 수 있도록 최적화하는 과정**을 말합니다.

주요 목표는 웹사이트의 가시성을 높여 더 많은 방문자와 잠재 고객을 유치하는 것입니다. SEO는 키워드 연구, 콘텐츠 최적화, 백링크 구축 등 여러 기술과 전략을 포함합니다.

# 개선

Lighthouse 진단 결과를 바탕으로 SEO 점수를 개선하기 위해 다음 두 가지 문제를 해결하였습니다.

1. **Document does not have a meta description** 
2. **robots.txt is not valid**

## 1. **Document does not have a meta description**

`<meta name="description">` 요소는 **검색 엔진이 검색 결과에 표시하는 페이지 콘텐츠 요약을 제공**합니다. 품질이 높고 고유한 메타 설명은 페이지를 더욱 관련성 있게 보이게 하며 검색 트래픽을 증가시킬 수 있습니다.

### 문제점

페이지에 `<meta name="description">` 요소가 없어 Lighthouse 진단에서 실패로 표시되었습니다.

### 해결 방법

다음과 같이 `head` 태그에 서비스를 설명하는 `<meta name="description">` 요소를 추가했습니다:

```
<meta
      name="description"
      content="Connected knowledge management tools for collaboration"
/>
```

## 2. **robots.txt is not valid**

robots.txt는 **웹사이트에서 크롤링하며 정보를 수집하는 검색엔진 크롤러(또는 검색 로봇)가 액세스 하거나 정보수집을 해도 되는 페이지가 무엇인지, 해서는 안 되는 페이지가 무엇인지 알려주는 역할을 하는 .txt (텍스트) 파일**입니다. robots.txt 파일은 검색엔진 크롤러가 웹사이트에 접속하여 정보 수집을 하며 보내는 요청(request)으로 인해 사이트 과부하되는 것을 방지하기 위해 사용됩니다.

### 문제점

웹사이트에 `robots.txt` 파일이 존재하지 않아 Lighthouse 진단에서 실패로 표시되었습니다.

### 해결 방법

기본적인 형태의 `robots.txt` 파일을 `public` 폴더에 추가했습니다:

```
User-agent: *
Allow: /
```

# 결과

위 두 가지 요소를 수정한 후 다시 Lighthouse 검사를 진행한 결과, SEO 점수가 **83점에서 100점**으로 개선되었습니다.

# 참고 문헌

https://brunch.co.kr/@dongdong1/22

https://developer.chrome.com/docs/lighthouse/seo/meta-description?utm_source=lighthouse&utm_medium=devtools

https://www.ascentkorea.com/meta-description-seo/

https://developer.chrome.com/docs/lighthouse/seo/invalid-robots-txt?utm_source=lighthouse&utm_medium=devtools

https://seo.tbwakorea.com/blog/robots-txt-complete-guide/