[lighthouse 개선(1) - FCP(**사용하지 않는 자바스크립트 줄이기**)](https://www.notion.so/lighthouse-1-FCP-775220d3abf14e6199a861a84b109297?pvs=21) 에 이어서 FCP 지표를 개선하려합니다.

vite에 의해 번들링된 앱은 최적화되지만 앱이 커지면 번들의 크기도 커집니다, **앱의 규모가 커짐에 따라 번들링되어 제공되는 파일의 크기도 커지게 되어 초기 로딩 속도가 느려집니다.**

최초 페이지에 집입하면 웹팩에서 압축한 번들 파일을 다운 받고, 페이지 전체의 리소스를 다운 받게 됩니다. 즉, 당장 필요하지 않은 페이지의 리소스도 다운받습니다.

이러한 문제를 해결하기 위해 **Code Splitting**을 적용하여 최초 페이지 진입에 필요한 모듈만 로딩(**lazy loading**) 되도록 하여 성능을 향상 시킬 수 있습니다.

# 코드 분할

![image](https://github.com/user-attachments/assets/e1561a68-1dc8-46f4-8e4f-2d3e1283099e)

https://crystallize.com/comics/no-code-splitting-vs-code-splitting

코드 분할은 **런타임에 여러 번들을 동적으로 만들고 불러오는 것**으로 [Webpack](https://webpack.js.org/guides/code-splitting/), [Rollup](https://rollupjs.org/guide/en/#code-splitting)과 Browserify [factor-bundle](https://github.com/browserify/factor-bundle) 같은 번들러가 지원하는 기능입니다.

코드 분할은 여러분의 앱을 “지연 로딩” 하게 도와주고 앱 사용자에게 획기적인 성능 향상을 하게 합니다. 앱의 코드 양을 줄이지 않고도 사용자가 필요하지 않은 코드를 불러오지 않게 하며 앱의 초기화 로딩에 필요한 비용을 줄여줍니다.

<aside>

**lazy loading**

리소스를 비차단(non-blocking) 방식으로 필요할 때만 로드하여 중요한 렌더링 경로를 단축시키는 전략입니다. 일반적으로 사용자 상호작용(스크롤, 클릭 등)에 따라 로드가 발생합니다.

</aside>

React에서는 코드 스플리팅을 더욱 쉽게 구현할 수 있도록 **React.Lazy**와 **Suspense**라는 기능을 제공합니다. 

## React.lazy

React.Lazy는 **동적으로 컴포넌트를 로드하기 위한 React의 레이지 로딩 함수**입니다. 컴포넌트를 필요한 시점에 로드하며, 필요한 모듈을 자동으로 분리하여 별도의 번들로 생성합니다.

React.lazy는 **동적 import()**를 호출하는 함수를 인자로 가집니다.

```jsx
const OtherComponent = React.lazy(() => import('./OtherComponent'));
```

<aside>

### **동적 import(Dynamic import)**

동적 import는 일반적인 정적인 Module Import를 필요한 시점 에 로드 할 수 있도록 도와줍니다. 이를 이용하면 거대한 하나의 js를 여러개로 쪼갤 수 있고, 화면이 위치할때마다 import 하는 기법입니다.

`import(...)`표현식은 모듈을 읽고 내보내는 모든 것을 포함하는 객체를 담는 Promise를 반환합니다. 호출은 어디에서든 가능합니다.

</aside>

lazy 컴포넌트는 Suspense 컴포넌트 하위에서 렌더링되어야 합니다.

## Suspense

Suspense는 React.Lazy와 함께 사용되는 기능으로, **로딩 상태를 처리하기 위한 컴포넌트**입니다. Suspense 컴포넌트는 로딩 중인 동안 특정한 UI를 렌더링할 수 있어, 사용자 친화적인 환경을 구성할수 있게 도와줍니다.

```jsx
import React, { lazy, Suspense } from 'react';

const LazyComponent = lazy(() => import('./NeedComponent'));

const App = () => {
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        <LazyComponent />
      </Suspense>
    </div>
  );
};

export default App;
```

위의 예시에서 Suspense 컴포넌트의 fallback 속성을 사용하여 로딩 중에 보여줄 대체 컨텐츠를 설정합니다. 대체 컨텐츠는 JSX 문법으로 작성합니다.

Suspense 컴포넌트로 감싼 LazyComponent 컴포넌트를 렌더링하는 시점에서 해당 컴포넌트가 비동기적으로 로드됩니다. 로드되기 전에는 fallback에 설정한 로딩 메시지가 보여지며, 로드가 완료되면 실제 컴포넌트가 렌더링됩니다.

# 개선하기

OctoDocs는 페이지 이동이 많은 서비스가 아니므로, 페이지 단위보다는 최초 페이지 진입 시 보이지 않는 컴포넌트를 개선 대상으로 결정하였습니다.

![image](https://github.com/user-attachments/assets/ebbc10b2-4cb8-499c-8f86-b850cbb43d0d)

- Editor
- 워크스페이스 리스트 (비로그인: 로그인 화면, 로그인: 워크스페이스)
- 페이지 리스트
- 공유, 사용자 및 커서 정보
- 노드 도구 선택

---

### 개선 방식

1. 개선 대상들은 React.lazy()와 Suspense를 이용하여 code splitting 적용
2. fallback 컴포넌트들은 tailwind의 `animate-pulse`를 사용해서 스켈레톤 UI를 구현함.

- **UserInfoView 컴포넌트**
    
    ```jsx
    import { lazy } from "react";
    import { LogoBtn } from "@/features/pageSidebar";
    import { Popover, Skeleton } from "@/shared/ui";
    import { Suspense } from "react";
    
    const WorkspacePanel = lazy(
      () => import("@/features/workspace/ui/WorkspacePanel"),
    );
    
    export function UserInfoView() {
      return (
        <div className="flex flex-row items-center gap-2">
          <Popover align="start" offset={{ x: -7, y: 16 }}>
            <Popover.Trigger>
              <LogoBtn />
            </Popover.Trigger>
            <Popover.Content className="rounded-lg border border-neutral-200 bg-white shadow-md">
              <Suspense fallback={<Skeleton className="h-[228px] w-[282px]" />}>
                <WorkspacePanel />
              </Suspense>
            </Popover.Content>
          </Popover>
        </div>
    ```
    
- **Skeleton 컴포넌트**
    
    ```jsx
    import { cn } from "@/shared/lib";
    
    interface SkeletonProps {
      className: string;
    }
    
    export function Skeleton({ className }: SkeletonProps) {
      return (
        <div
          className={cn(
            "h-full animate-pulse bg-gray-200 bg-gradient-to-r from-gray-200 via-gray-300 to-gray-200",
            className,
          )}
        />
      );
    }
    ```
    

## 결과

Code Splitting과 Lazy Loading을 적용한 결과, FCP 지표와 초기 로딩 성능이 다음과 같이 개선되었습니다

| 항목 | 개선 비율 (%) |
| --- | --- |
| **FCP** | **35.85%** |
| **LCP** | **37.25%** |
| **Speed Index** | **23.73%** |

# 참고 문헌

https://ko.legacy.reactjs.org/docs/code-splitting.html

https://velog.io/@ellie12/React.lazy-FCP-TTI-%EA%B0%9C%EC%84%A0#-reactlazy%EC%9D%84-%ED%86%B5%ED%95%9C-%EA%B0%9C%EC%84%A0

https://velog.io/@rl0425/Code-Splitting

https://kyounghwan01.github.io/blog/React/optimize-performance/code-splitting/#code-splitting-%E1%84%87%E1%85%A1%E1%86%BC%E1%84%87%E1%85%A5%E1%86%B8-2

https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading<html>
<body>
<!--StartFragment--><p><a href="https://www.notion.so/lighthouse-1-FCP-775220d3abf14e6199a861a84b109297?pvs=21">lighthouse 개선(1) - FCP(<strong>사용하지 않는 자바스크립트 줄이기</strong>)</a> 에 이어서 FCP 지표를 개선하려합니다.</p>
<p>vite에 의해 번들링된 앱은 최적화되지만 앱이 커지면 번들의 크기도 커집니다, <strong>앱의 규모가 커짐에 따라 번들링되어 제공되는 파일의 크기도 커지게 되어 초기 로딩 속도가 느려집니다.</strong></p>
<p>최초 페이지에 집입하면 웹팩에서 압축한 번들 파일을 다운 받고, 페이지 전체의 리소스를 다운 받게 됩니다. 즉, 당장 필요하지 않은 페이지의 리소스도 다운받습니다.</p>
<p>이러한 문제를 해결하기 위해 <strong>Code Splitting</strong>을 적용하여 최초 페이지 진입에 필요한 모듈만 로딩(<strong>lazy loading</strong>) 되도록 하여 성능을 향상 시킬 수 있습니다.</p>
<h1>코드 분할</h1>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/1b479329-d03f-4ba4-9783-652da640e57a/3856303f-cb3f-491b-9a14-cf843fd33156/image.png" alt="https://crystallize.com/comics/no-code-splitting-vs-code-splitting"></p>
<p><a href="https://crystallize.com/comics/no-code-splitting-vs-code-splitting">https://crystallize.com/comics/no-code-splitting-vs-code-splitting</a></p>
<p>코드 분할은 <strong>런타임에 여러 번들을 동적으로 만들고 불러오는 것</strong>으로 <a href="https://webpack.js.org/guides/code-splitting/">Webpack</a>, <a href="https://rollupjs.org/guide/en/#code-splitting">Rollup</a>과 Browserify (<a href="https://github.com/browserify/factor-bundle">factor-bundle</a>) 같은 번들러가 지원하는 기능입니다.</p>
<p>코드 분할은 여러분의 앱을 “지연 로딩” 하게 도와주고 앱 사용자에게 획기적인 성능 향상을 하게 합니다. 앱의 코드 양을 줄이지 않고도 사용자가 필요하지 않은 코드를 불러오지 않게 하며 앱의 초기화 로딩에 필요한 비용을 줄여줍니다.</p>
<p>&lt;aside&gt;</p>
<p><strong>lazy loading</strong></p>
<p>리소스를 비차단(non-blocking) 방식으로 필요할 때만 로드하여 중요한 렌더링 경로를 단축시키는 전략입니다. 일반적으로 사용자 상호작용(스크롤, 클릭 등)에 따라 로드가 발생합니다.</p>
<p>&lt;/aside&gt;</p>
<p>React에서는 코드 스플리팅을 더욱 쉽게 구현할 수 있도록 <strong>React.Lazy</strong>와 <strong>Suspense</strong>라는 기능을 제공합니다.</p>
<h2>React.lazy</h2>
<p>React.Lazy는 <strong>동적으로 컴포넌트를 로드하기 위한 React의 레이지 로딩 함수</strong>입니다. 컴포넌트를 필요한 시점에 로드하며, 필요한 모듈을 자동으로 분리하여 별도의 번들로 생성합니다.</p>
<p>React.lazy는 **동적 import()**를 호출하는 함수를 인자로 가집니다.</p>
<pre><code class="language-jsx">const OtherComponent = 
				React.lazy(() =&gt; import('./OtherComponent'));
</code></pre>
<p>&lt;aside&gt;</p>
<h3><strong>동적 import(Dynamic import)</strong></h3>
<p>동적 import는 일반적인 정적인 Module Import를 필요한 시점 에 로드 할 수 있도록 도와줍니다. 이를 이용하면 거대한 하나의 js를 여러개로 쪼갤 수 있고, 화면이 위치할때마다 import 하는 기법입니다.</p>
<p><code>import(...)</code>표현식은 모듈을 읽고 내보내는 모든 것을 포함하는 객체를 담는 Promise를 반환합니다. 호출은 어디에서든 가능합니다.</p>
<p>&lt;/aside&gt;</p>
<p>lazy 컴포넌트는 Suspense 컴포넌트 하위에서 렌더링되어야 합니다.</p>
<h2>Suspense</h2>
<p>Suspense는 React.Lazy와 함께 사용되는 기능으로, <strong>로딩 상태를 처리하기 위한 컴포넌트</strong>입니다. Suspense 컴포넌트는 로딩 중인 동안 특정한 UI를 렌더링할 수 있어, 사용자 친화적인 환경을 구성할수 있게 도와줍니다.</p>
<pre><code class="language-jsx">import React, { lazy, Suspense } from 'react';

const LazyComponent = lazy(() =&gt; import('./NeedComponent'));

const App = () =&gt; {
  return (
    &lt;div&gt;
      &lt;Suspense fallback={&lt;div&gt;Loading...&lt;/div&gt;}&gt;
        &lt;LazyComponent /&gt;
      &lt;/Suspense&gt;
    &lt;/div&gt;
  );
};

export default App;
</code></pre>
<p>위의 예시에서 Suspense 컴포넌트의 fallback 속성을 사용하여 로딩 중에 보여줄 대체 컨텐츠를 설정합니다. 대체 컨텐츠는 JSX 문법으로 작성합니다.</p>
<p>Suspense 컴포넌트로 감싼 LazyComponent 컴포넌트를 렌더링하는 시점에서 해당 컴포넌트가 비동기적으로 로드됩니다. 로드되기 전에는 fallback에 설정한 로딩 메시지가 보여지며, 로드가 완료되면 실제 컴포넌트가 렌더링됩니다.</p>
<h1>개선하기</h1>
<p>OctoDocs는 페이지 이동이 많은 서비스가 아니므로, 페이지 단위보다는 최초 페이지 진입 시 보이지 않는 컴포넌트를 개선 대상으로 결정하였습니다.</p>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/1b479329-d03f-4ba4-9783-652da640e57a/1e52f2a0-d06d-4f21-b76e-a50fc3e956c9/image.png" alt="image.png"></p>
<ul>
<li>Editor</li>
<li>워크스페이스 리스트 (비로그인: 로그인 화면, 로그인: 워크스페이스)</li>
<li>페이지 리스트</li>
<li>공유, 사용자 및 커서 정보</li>
<li>노드 도구 선택</li>
</ul>
<hr>
<h3>개선 방식</h3>
<ol>
<li>개선 대상들은 React.lazy()와 Suspense를 이용하여 code splitting 적용</li>
<li>fallback 컴포넌트들은 tailwind의 <code>animate-pulse</code>를 사용해서 스켈레톤 UI를 구현함.</li>
</ol>
<ul>
<li>
<p><strong>UserInfoView 컴포넌트</strong></p>
<pre><code class="language-jsx">import { lazy } from &quot;react&quot;;
import { LogoBtn } from &quot;@/features/pageSidebar&quot;;
import { Popover, Skeleton } from &quot;@/shared/ui&quot;;
import { Suspense } from &quot;react&quot;;

const WorkspacePanel = lazy(
  () =&gt; import(&quot;@/features/workspace/ui/WorkspacePanel&quot;),
);

export function UserInfoView() {
  return (
    &lt;div className=&quot;flex flex-row items-center gap-2&quot;&gt;
      &lt;Popover align=&quot;start&quot; offset={{ x: -7, y: 16 }}&gt;
        &lt;Popover.Trigger&gt;
          &lt;LogoBtn /&gt;
        &lt;/Popover.Trigger&gt;
        &lt;Popover.Content className=&quot;rounded-lg border border-neutral-200 bg-white shadow-md&quot;&gt;
          &lt;Suspense fallback={&lt;Skeleton className=&quot;h-[228px] w-[282px]&quot; /&gt;}&gt;
            &lt;WorkspacePanel /&gt;
          &lt;/Suspense&gt;
        &lt;/Popover.Content&gt;
      &lt;/Popover&gt;
    &lt;/div&gt;
</code></pre>
</li>
<li>
<p><strong>Skeleton 컴포넌트</strong></p>
<pre><code class="language-jsx">import { cn } from &quot;@/shared/lib&quot;;

interface SkeletonProps {
  className: string;
}

export function Skeleton({ className }: SkeletonProps) {
  return (
    &lt;div
      className={cn(
        &quot;h-full animate-pulse bg-gray-200 bg-gradient-to-r from-gray-200 via-gray-300 to-gray-200&quot;,
        className,
      )}
    /&gt;
  );
}
</code></pre>
</li>
</ul>
<h2>결과</h2>
<p>Code Splitting과 Lazy Loading을 적용한 결과, FCP 지표와 초기 로딩 성능이 다음과 같이 개선되었습니다</p>

항목 | 개선 비율 (%)
-- | --
FCP | 35.85%
LCP | 37.25%
Speed Index | 23.73%


<h1>참고 문헌</h1>
<p><a href="https://ko.legacy.reactjs.org/docs/code-splitting.html">https://ko.legacy.reactjs.org/docs/code-splitting.html</a></p>
<p><a href="https://velog.io/@ellie12/React.lazy-FCP-TTI-%EA%B0%9C%EC%84%A0#-reactlazy%EC%9D%84-%ED%86%B5%ED%95%9C-%EA%B0%9C%EC%84%A0">https://velog.io/@ellie12/React.lazy-FCP-TTI-개선#-reactlazy을-통한-개선</a></p>
<p><a href="https://velog.io/@rl0425/Code-Splitting">https://velog.io/@rl0425/Code-Splitting</a></p>
<p><a href="https://kyounghwan01.github.io/blog/React/optimize-performance/code-splitting/#code-splitting-%E1%84%87%E1%85%A1%E1%86%BC%E1%84%87%E1%85%A5%E1%86%B8-2">https://kyounghwan01.github.io/blog/React/optimize-performance/code-splitting/#code-splitting-방법-2</a></p>
<p><a href="https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading">https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading</a></p>
<!-- notionvc: 3f6a5b86-e523-4c48-a711-e5af484591b3 --><!--EndFragment-->
</body>
</html>[lighthouse 개선(1) - FCP(**사용하지 않는 자바스크립트 줄이기**)](https://www.notion.so/lighthouse-1-FCP-775220d3abf14e6199a861a84b109297?pvs=21) 에 이어서 FCP 지표를 개선하려합니다.

vite에 의해 번들링된 앱은 최적화되지만 앱이 커지면 번들의 크기도 커집니다, **앱의 규모가 커짐에 따라 번들링되어 제공되는 파일의 크기도 커지게 되어 초기 로딩 속도가 느려집니다.**

최초 페이지에 집입하면 웹팩에서 압축한 번들 파일을 다운 받고, 페이지 전체의 리소스를 다운 받게 됩니다. 즉, 당장 필요하지 않은 페이지의 리소스도 다운받습니다.

이러한 문제를 해결하기 위해 **Code Splitting**을 적용하여 최초 페이지 진입에 필요한 모듈만 로딩(**lazy loading**) 되도록 하여 성능을 향상 시킬 수 있습니다.

# 코드 분할

![https://crystallize.com/comics/no-code-splitting-vs-code-splitting](https://prod-files-secure.s3.us-west-2.amazonaws.com/1b479329-d03f-4ba4-9783-652da640e57a/3856303f-cb3f-491b-9a14-cf843fd33156/image.png)

https://crystallize.com/comics/no-code-splitting-vs-code-splitting

코드 분할은 **런타임에 여러 번들을 동적으로 만들고 불러오는 것**으로 [[Webpack](https://webpack.js.org/guides/code-splitting/)](https://webpack.js.org/guides/code-splitting/), [[Rollup](https://rollupjs.org/guide/en/#code-splitting)](https://rollupjs.org/guide/en/#code-splitting)과 Browserify ([[factor-bundle](https://github.com/browserify/factor-bundle)](https://github.com/browserify/factor-bundle)) 같은 번들러가 지원하는 기능입니다.

코드 분할은 여러분의 앱을 “지연 로딩” 하게 도와주고 앱 사용자에게 획기적인 성능 향상을 하게 합니다. 앱의 코드 양을 줄이지 않고도 사용자가 필요하지 않은 코드를 불러오지 않게 하며 앱의 초기화 로딩에 필요한 비용을 줄여줍니다.

<aside>

**lazy loading**

리소스를 비차단(non-blocking) 방식으로 필요할 때만 로드하여 중요한 렌더링 경로를 단축시키는 전략입니다. 일반적으로 사용자 상호작용(스크롤, 클릭 등)에 따라 로드가 발생합니다.

</aside>

React에서는 코드 스플리팅을 더욱 쉽게 구현할 수 있도록 **React.Lazy**와 **Suspense**라는 기능을 제공합니다. 

## React.lazy

React.Lazy는 **동적으로 컴포넌트를 로드하기 위한 React의 레이지 로딩 함수**입니다. 컴포넌트를 필요한 시점에 로드하며, 필요한 모듈을 자동으로 분리하여 별도의 번들로 생성합니다.

React.lazy는 **동적 import()**를 호출하는 함수를 인자로 가집니다.

```jsx
const OtherComponent = 
				React.lazy(() => import('./OtherComponent'));
```

<aside>

### **동적 import(Dynamic import)**

동적 import는 일반적인 정적인 Module Import를 필요한 시점 에 로드 할 수 있도록 도와줍니다. 이를 이용하면 거대한 하나의 js를 여러개로 쪼갤 수 있고, 화면이 위치할때마다 import 하는 기법입니다.

`import(...)`표현식은 모듈을 읽고 내보내는 모든 것을 포함하는 객체를 담는 Promise를 반환합니다. 호출은 어디에서든 가능합니다.

</aside>

lazy 컴포넌트는 Suspense 컴포넌트 하위에서 렌더링되어야 합니다.

## Suspense

Suspense는 React.Lazy와 함께 사용되는 기능으로, **로딩 상태를 처리하기 위한 컴포넌트**입니다. Suspense 컴포넌트는 로딩 중인 동안 특정한 UI를 렌더링할 수 있어, 사용자 친화적인 환경을 구성할수 있게 도와줍니다.

```jsx
import React, { lazy, Suspense } from 'react';

const LazyComponent = lazy(() => import('./NeedComponent'));

const App = () => {
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        <LazyComponent />
      </Suspense>
    </div>
  );
};

export default App;
```

위의 예시에서 Suspense 컴포넌트의 fallback 속성을 사용하여 로딩 중에 보여줄 대체 컨텐츠를 설정합니다. 대체 컨텐츠는 JSX 문법으로 작성합니다.

Suspense 컴포넌트로 감싼 LazyComponent 컴포넌트를 렌더링하는 시점에서 해당 컴포넌트가 비동기적으로 로드됩니다. 로드되기 전에는 fallback에 설정한 로딩 메시지가 보여지며, 로드가 완료되면 실제 컴포넌트가 렌더링됩니다.

# 개선하기

OctoDocs는 페이지 이동이 많은 서비스가 아니므로, 페이지 단위보다는 최초 페이지 진입 시 보이지 않는 컴포넌트를 개선 대상으로 결정하였습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/1b479329-d03f-4ba4-9783-652da640e57a/1e52f2a0-d06d-4f21-b76e-a50fc3e956c9/image.png)

- Editor
- 워크스페이스 리스트 (비로그인: 로그인 화면, 로그인: 워크스페이스)
- 페이지 리스트
- 공유, 사용자 및 커서 정보
- 노드 도구 선택

---

### 개선 방식

1. 개선 대상들은 React.lazy()와 Suspense를 이용하여 code splitting 적용
2. fallback 컴포넌트들은 tailwind의 `animate-pulse`를 사용해서 스켈레톤 UI를 구현함.

- **UserInfoView 컴포넌트**
    
    ```jsx
    import { lazy } from "react";
    import { LogoBtn } from "@/features/pageSidebar";
    import { Popover, Skeleton } from "@/shared/ui";
    import { Suspense } from "react";
    
    const WorkspacePanel = lazy(
      () => import("@/features/workspace/ui/WorkspacePanel"),
    );
    
    export function UserInfoView() {
      return (
        <div className="flex flex-row items-center gap-2">
          <Popover align="start" offset={{ x: -7, y: 16 }}>
            <Popover.Trigger>
              <LogoBtn />
            </Popover.Trigger>
            <Popover.Content className="rounded-lg border border-neutral-200 bg-white shadow-md">
              <Suspense fallback={<Skeleton className="h-[228px] w-[282px]" />}>
                <WorkspacePanel />
              </Suspense>
            </Popover.Content>
          </Popover>
        </div>
    ```
    
- **Skeleton 컴포넌트**
    
    ```jsx
    import { cn } from "@/shared/lib";
    
    interface SkeletonProps {
      className: string;
    }
    
    export function Skeleton({ className }: SkeletonProps) {
      return (
        <div
          className={cn(
            "h-full animate-pulse bg-gray-200 bg-gradient-to-r from-gray-200 via-gray-300 to-gray-200",
            className,
          )}
        />
      );
    }
    ```
    

## 결과

Code Splitting과 Lazy Loading을 적용한 결과, FCP 지표와 초기 로딩 성능이 다음과 같이 개선되었습니다

| 항목 | 개선 비율 (%) |
| --- | --- |
| **FCP** | **35.85%** |
| **LCP** | **37.25%** |
| **Speed Index** | **23.73%** |

# 참고 문헌

https://ko.legacy.reactjs.org/docs/code-splitting.html

https://velog.io/@ellie12/React.lazy-FCP-TTI-%EA%B0%9C%EC%84%A0#-reactlazy%EC%9D%84-%ED%86%B5%ED%95%9C-%EA%B0%9C%EC%84%A0

https://velog.io/@rl0425/Code-Splitting

https://kyounghwan01.github.io/blog/React/optimize-performance/code-splitting/#code-splitting-%E1%84%87%E1%85%A1%E1%86%BC%E1%84%87%E1%85%A5%E1%86%B8-2

https://developer.mozilla.org/en-US/docs/Web/Performance/Lazy_loading