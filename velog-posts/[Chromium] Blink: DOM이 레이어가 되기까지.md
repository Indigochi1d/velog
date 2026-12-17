<p><img alt="chromium" src="https://velog.velcdn.com/images/indigochi1d/post/c99c518a-41e5-4cb7-91e3-140965df6630/image.jpg" /></p>
<blockquote>
<p><strong>Chromium Rendering Pipeline 시리즈</strong></p>
<ol>
<li><strong>Blink — DOM이 Layer가 되기까지 (이번 글)</strong></li>
<li>cc — Layer가 Frame이 되기까지 </li>
<li>Viz — Frame이 화면에 나오기까지 </li>
</ol>
<p>이번 글은 renderer process의 main thread에서 Blink가 DOM을 cc에 넘길 Layer로 바꾸는 과정까지 다룹니다.</p>
</blockquote>
<hr />
<h2 id="0-전체-그림에서-어디쯤인가">0. 전체 그림에서 어디쯤인가</h2>
<p><img alt="Fig. 1. 시리즈 전체 구조. 이번 글은 Blink 줄을 다룬다." src="https://velog.velcdn.com/images/indigochi1d/post/769b0107-e9a6-4db4-8c4f-d3387e95655e/image.png" /></p>
<p>Chromium에서 화면 한 장, 즉 frame 하나는 세 곳을 차례로 거쳐 만들어집니다.</p>
<ul>
<li><strong>Blink</strong>: renderer process의 main thread에서 돌아갑니다. HTML과 CSS를 해석해서 &quot;무엇을 어디에 어떻게 그릴지&quot;를 정합니다.</li>
<li><strong>cc</strong> (Chromium Compositor): 같은 renderer process의 compositor thread에서 돌아갑니다. Blink가 넘긴 결과를 pixel로 만들고 frame으로 묶습니다.</li>
<li><strong>Viz</strong>: GPU process에서 돌아갑니다. 여러 renderer와 브라우저 UI가 보낸 frame을 합쳐 실제 화면에 내보냅니다.</li>
</ul>
<p>Fig. 1에서 진하게 표시한 첫 줄이 이번 글의 범위입니다. Blink의 일은 오른쪽 끝의 <strong>commit</strong>에서 끝나고, 그다음부터는 cc의 몫입니다. cc와 Viz는 2편과 3편에서 다룹니다.</p>
<hr />
<h2 id="1-blink가-하는-일">1. Blink가 하는 일</h2>
<p><img alt="Fig. 2. Blink의 여섯 단계와 각 단계가 만들어내는 결과물" src="https://velog.velcdn.com/images/indigochi1d/post/16715a26-b882-4485-ba9a-9871dc762b4e/image.png" /></p>
<p>Blink가 하는 일을 한 문장으로 줄이면 이렇습니다.</p>
<blockquote>
<p><strong>Blink는 DOM을 cc가 이해할 수 있는 형태, 즉 cc::Layer 목록과 cc property tree로 바꾼다.</strong></p>
</blockquote>
<p>이 일은 Fig. 2처럼 여섯 단계로 나뉩니다. 각 단계는 앞 단계의 결과물(오른쪽 칸)을 입력으로 받아 새 결과물을 만들고, 그 결과물이 다시 다음 단계의 입력이 됩니다.</p>
<table>
<thead>
<tr>
<th>단계</th>
<th>하는 일</th>
<th>결과물</th>
</tr>
</thead>
<tbody><tr>
<td>DOM</td>
<td>HTML parser와 script가 node tree를 만든다</td>
<td>DOM tree</td>
</tr>
<tr>
<td>Style</td>
<td>각 element에 적용될 최종 CSS 값을 계산한다</td>
<td>ComputedStyle</td>
</tr>
<tr>
<td>Layout</td>
<td>각 box의 위치와 크기를 계산한다</td>
<td>Fragment tree</td>
</tr>
<tr>
<td>Pre-paint</td>
<td>그리기에 필요한 속성을 tree로 정리한다</td>
<td>Property trees</td>
</tr>
<tr>
<td>Paint</td>
<td>그리기 명령을 기록한다</td>
<td>Paint artifact</td>
</tr>
<tr>
<td>Layerize</td>
<td>그리기 명령을 Layer 단위로 묶는다</td>
<td>cc::Layer list + cc property trees</td>
</tr>
</tbody></table>
<p>여기서 기억해 둘 점이 두 가지 있습니다.</p>
<p>첫째, <strong>이 여섯 단계는 모두 main thread에서 돌아갑니다.</strong> JavaScript가 실행되는 바로 그 thread입니다. 그래서 오래 걸리는 script가 있으면 그동안 Blink는 다음 frame을 준비하지 못합니다.</p>
<p>둘째, <strong>이 과정은 매 frame마다 처음부터 다시 돌지 않습니다.</strong> 바뀐 것이 있을 때, 바뀐 부분에 필요한 단계만 다시 돕니다. 이 내용은 마지막 절의 Fig. 7에서 정리합니다.</p>
<hr />
<h2 id="2-dom-style-layout-무엇을-어디에">2. DOM, Style, Layout: 무엇을, 어디에</h2>
<p><img alt="Fig. 3. Style은 어떤 element가 box를 가질지 정하고, Layout은 각 box에 위치와 크기를 준다." src="https://velog.velcdn.com/images/indigochi1d/post/153b67e4-8d1f-4110-919b-5d2c221e6c35/image.png" /></p>
<p>Fig. 3은 같은 문서가 세 단계를 거치며 세 가지 tree로 바뀌는 모습입니다.</p>
<p><strong>DOM tree</strong> (왼쪽)는 HTML parser가 만들고 script가 수정하는 node tree입니다. 문서의 구조를 담고 있을 뿐, 화면에 어떻게 보일지에 대한 정보는 아직 없습니다.</p>
<p><strong>Style</strong> 단계는 각 element에 대해 cascade, 상속, 기본값 같은 CSS 규칙을 모두 적용해 <strong>ComputedStyle</strong>을 계산합니다. ComputedStyle은 그 element에 최종적으로 적용되는 CSS 값의 묶음입니다.</p>
<p>DOM tree와 ComputedStyle을 합치면 <strong>Layout tree</strong> (가운데)가 만들어집니다. Layout tree의 node는 <strong>LayoutObject</strong>라고 부르고, 화면에 box를 만드는 element만 LayoutObject를 가집니다. 그래서 두 tree의 모양은 같지 않습니다. Fig. 3에서 <code>display: none</code>인 element는 DOM tree에는 있지만 Layout tree에는 자리가 없습니다(점선 칸). box가 없으니 이후의 Layout과 Paint에서도 완전히 빠집니다.</p>
<p><strong>Layout</strong> 단계는 Layout tree를 따라가며 각 box의 위치와 크기를 계산하고, 그 결과를 <strong>Fragment tree</strong> (오른쪽)로 만듭니다. Fragment는 &quot;위치와 크기가 확정된 box 한 조각&quot;입니다. LayoutObject 하나가 fragment 하나와 짝을 이루는 게 기본이지만 항상 그렇지는 않습니다. Fig. 3 오른쪽 아래처럼 text 하나가 두 줄로 줄바꿈되면 line box fragment가 두 개 생기고, 여러 column이나 page로 나뉘는 content도 fragment가 여러 개로 나뉩니다.</p>
<p>Fragment tree는 한번 만들어지면 바뀌지 않는(immutable) 결과물입니다. 다음 단계들은 이 fragment tree를 읽기만 합니다.</p>
<hr />
<h2 id="3-pre-paint-property-tree-만들기">3. Pre-paint: Property tree 만들기</h2>
<p><img alt="Fig. 4. Pre-paint는 transform, clip, effect, scroll 네 가지 property tree를 만든다." src="https://velog.velcdn.com/images/indigochi1d/post/a5b1ca46-f65c-43bd-86d9-922a2281cf5e/image.png" /></p>
<p>Layout이 끝나면 각 box의 위치와 크기는 정해졌습니다. 하지만 실제로 그리려면 정보가 더 필요합니다. 이 box는 회전되어 있는가, 부모의 <code>overflow: hidden</code>에 잘리는가, 반투명한가, 스크롤되는 영역 안에 있는가 같은 것들입니다.</p>
<p>Pre-paint는 이 정보를 Layout tree와 따로 떼어 <strong>네 가지 property tree</strong>로 정리합니다(Fig. 4).</p>
<ul>
<li><strong>Transform tree</strong>: 좌표계를 정합니다. CSS <code>transform</code>뿐 아니라 <strong>scroll offset도 transform으로 표현</strong>됩니다. 스크롤은 결국 내용을 옮기는 일이기 때문입니다.</li>
<li><strong>Clip tree</strong>: 어디까지 보이는지를 정합니다. <code>overflow: hidden</code>, <code>border-radius</code>로 생기는 잘림 등이 여기에 들어갑니다.</li>
<li><strong>Effect tree</strong>: 어떻게 섞어 그릴지를 정합니다. <code>opacity</code>, <code>filter</code>, blend mode, mask 등이 여기에 들어갑니다.</li>
<li><strong>Scroll tree</strong>: 무엇이 스크롤될 수 있는지와 스크롤 범위를 담습니다. 실제 offset은 transform tree에 있고, scroll tree는 main thread가 아닌 다른 thread도 스크롤을 처리할 수 있도록 필요한 정보를 따로 담아 둡니다.</li>
</ul>
<p>각 node는 부모 node를 가리키고 실제 효과는 root까지 올라가며 쌓입니다. 예를 들어 어떤 box의 최종 위치는 자기 transform node부터 root까지의 transform을 모두 곱한 결과입니다.</p>
<p>그렇다면 왜 Layout tree와 별도로 tree를 만들까요? 이유는 세 가지입니다.</p>
<ol>
<li><strong>시각 효과의 부모-자식 관계가 DOM의 부모-자식 관계와 다르기 때문입니다.</strong> 예를 들어 어떤 element가 잘리는지는 DOM 상의 부모가 아니라 containing block 관계에 따라 정해집니다. 그래서 효과마다 자기만의 tree가 필요합니다.</li>
<li><strong>바뀐 곳만 고칠 수 있기 때문입니다.</strong> 그리는 대상 하나하나는 네개의 tree의 node를 하나씩 가리킵니다(Fig. 4 아래 줄). 그래서 어떤 element의 <code>transform</code>이 바뀌면 transform node 하나만 고치면 되고, 그 element의 그리기 명령이나 Layout은 건드릴 필요가 없습니다.</li>
<li><strong>cc도 같은 구조를 쓰기 때문입니다.</strong> Blink의 property tree는 마지막 단계에서 거의 그대로 cc property tree로 옮겨집니다. main thread와 compositor thread가 같은 모델을 공유하기 때문에, cc가 main thread 없이 스크롤이나 일부 animation을 처리할 수 있습니다. <strong>이 부분은 2편에서 더 자세히 다뤄보겠습니다.</strong></li>
</ol>
<p>참고로 Pre-paint에는 property tree를 만드는 일 말고도 <strong>paint invalidation</strong>이라는 일이 하나 더 있습니다. 앞 단계에서 바뀐 것을 보고 &quot;이번에 다시 그려야 하는 대상&quot;을 표시해 두는 일입니다. 이 표시는 바로 다음 Paint 단계에서 쓰입니다.</p>
<hr />
<h2 id="4-paint-그리기-명령-기록하기">4. Paint: 그리기 명령 기록하기</h2>
<p><img alt="Fig. 5. Paint는 display item을 기록하고, 같은 property tree state를 가진 이웃 item들을 paint chunk로 묶는다." src="https://velog.velcdn.com/images/indigochi1d/post/b5f68066-4397-48b1-8709-9eb6f1c12c77/image.png" /></p>
<p>이름과 달리 <strong>Paint 단계는 pixel을 칠하지 않습니다.</strong> 대신 &quot;배경을 칠해라&quot;, &quot;테두리를 그려라&quot;, &quot;글자를 그려라&quot; 같은 <strong>그리기 명령의 목록</strong>을 만듭니다. 이 명령 하나하나를 <strong>display item</strong>이라고 부릅니다(Fig. 5 왼쪽).</p>
<p>display item은 CSS가 정한 그리기 순서(paint order)대로 기록됩니다. 그리고 각 item은 Pre-paint에서 만든 property tree의 어느 node 아래에서 그려야 하는지, 즉 <strong>property tree state</strong>를 함께 기억합니다. Fig. 5의 <code>T</code>, <code>C</code>, <code>E</code>는 각각 transform, clip, effect node를 뜻합니다.</p>
<p>순서상 이웃한 item들이 같은 property tree state를 가지면 하나로 묶이는데, 이 묶음을 <strong>paint chunk</strong>라고 합니다(Fig. 5 오른쪽). Fig. 5에서 chunk 2의 image는 회전된 transform node 아래에 있어서 앞뒤 item과 따로 묶였고, chunk 3은 다른 clip과 effect 아래에 있어서 따로 묶였습니다.</p>
<p>display item 목록과 paint chunk를 합친 것이 Paint 단계의 결과물인 <strong>paint artifact</strong>입니다.</p>
<p>Paint 결과는 <strong>캐시됩니다.</strong> display item은 &quot;누가 그렸는가&quot;와 &quot;무엇을 그렸는가&quot;로 식별되기 때문에, 바뀌지 않은 대상의 item은 지난 frame의 것을 그대로 다시 씁니다. 실제로 다시 기록되는 것은 Pre-paint에서 invalidation 표시가 붙은 대상뿐입니다.</p>
<p><em><strong>이 명령들을 실제 pixel로 바꾸는 일(raster)은 Blink가 아니라 Chromium 내부 컴포넌트인 cc가 합니다. 이것도 2편의 주제입니다.</strong></em></p>
<hr />
<h2 id="5-layerize-layer로-묶기">5. Layerize: Layer로 묶기</h2>
<p><img alt="Fig. 6. Layerize는 paint chunk를 가능한 한 적은 수의 cc::Layer로 합친다." src="https://velog.velcdn.com/images/indigochi1d/post/fb118a26-c21c-4a19-a15d-d8005c7aeca0/image.png" /></p>
<p>Blink의 마지막 단계는 paint chunk들을 <strong>cc::Layer</strong>로 묶는 일입니다. 이 일은 <code>PaintArtifactCompositor</code>가 맡습니다. </p>
<blockquote>
<p><code>::</code>는 C++에서 소속을 나타내는 기호로, <strong>cc::Layer</strong>는 'cc에 속한 Layer'라는 뜻입니다(JavaScript의 <code>cc.Layer</code>와 비슷합니다).
<code>raster</code>는 <strong>그리기 명령을 실제 pixel로 바꾸는 일</strong>을 의미합니다.</p>
</blockquote>
<p>다시 원래 흐름으로 돌아와서 cc:Layer에 대해 설명해보겠습니다. cc::Layer는 cc가 따로 raster하고 따로 움직일 수 있는 단위입니다. Layer가 나뉘어 있으면 한 Layer를 움직여도 다른 Layer를 다시 raster할 필요가 없습니다. 대신 Layer마다 GPU memory를 차지합니다. 그래서 Layerize는 <strong>&quot;되도록 합치되, 꼭 필요한 곳에서만 나눈다&quot;</strong> 는 원칙으로 움직입니다.</p>
<p>구체적으로는 처음에 chunk마다 Layer 후보를 하나씩 만들고, 합칠 수 있는 후보끼리 합쳐 나갑니다. 합치지 못하게 막는 이유는 크게 세 가지입니다.</p>
<ol>
<li><strong>Direct compositing reason</strong>: <code>will-change: transform</code>, 3D transform, video, canvas, 진행 중인 transform이나 opacity animation처럼 &quot;이건 따로 움직일 것&quot;이라는 신호가 있으면 별도 Layer가 됩니다. Fig. 6의 chunk 2가 여기에 해당해 Layer B가 되었습니다.</li>
<li><strong>Overlap</strong>: 이미 별도 Layer가 된 content 위에 나중에 그려지는 content가 겹치면, 그리기 순서를 지키기 위해 그 content도 위쪽에 별도 Layer로 올라가야 합니다. Fig. 6의 chunk 4는 chunk 2 위에 겹쳐 그려지기 때문에 Layer C로 분리되었습니다. 반면 chunk 3은 chunk 2와 겹치지 않아서 아래쪽 Layer A에 합쳐졌습니다.</li>
<li><strong>Sparsity</strong>: 멀리 떨어진 두 chunk를 합치면 그 사이의 빈 공간까지 Layer가 커져 memory가 낭비됩니다. 낭비가 너무 크면 합치지 않습니다.</li>
</ol>
<p>Layer를 정하는 동시에 Blink의 property tree node 중 cc에 필요한 것들은 <strong>cc의 property tree node</strong>로 옮겨집니다. 이렇게 만들어진 cc::Layer 목록과 cc property tree가 Blink의 최종 결과물이고 이를 cc로 넘깁니다.</p>
<p>참고로 예전 Chromium은 Paint 전에 Layer를 먼저 정했습니다. 지금처럼 Paint가 끝난 뒤 paint chunk를 보고 Layer를 정하는 방식을 <strong>CompositeAfterPaint</strong>라고 부릅니다. 그리기 결과를 다 본 뒤에 정하기 때문에 더 정확하고 단순하게 Layer를 나눌 수 있습니다. Chromium에서 <a href="https://developer.chrome.com/docs/chromium/blinkng?hl=ko">BlinkNG</a> 로의 개편 이후로 이렇게 개선했다고 합니다.</p>
<hr />
<h2 id="6-매번-전부-다시-하지-않는다-invalidation">6. 매번 전부 다시 하지 않는다: Invalidation</h2>
<p><img alt="Fig. 7. 변경이 pipeline의 뒤쪽에서 들어올수록 비용이 적다." src="https://velog.velcdn.com/images/indigochi1d/post/ba9e8451-7727-4d21-bc8e-e85786ba9dbe/image.png" /></p>
<p>지금까지 여섯 단계를 순서대로 봤지만, 실제로는 매 frame마다 모든 단계가 처음부터 도는 일은 드뭅니다. Blink는 무엇이 바뀌었는지에 따라 필요한 단계만 다시 돌립니다. Fig. 7로 대표적인 네 가지의 경우를 설명해보겠습니다.</p>
<ul>
<li><strong>Geometry 변경</strong> (<code>width</code>, <code>height</code>, <code>font-size</code> 등): box의 크기나 위치가 바뀌므로 Layout부터 다시 돌고, 그 뒤의 모든 단계가 따라서 돕니다. 가장 비싼 경우입니다.</li>
<li><strong>Paint만 바뀌는 변경</strong> (<code>color</code>, <code>background</code> 등): 크기와 위치는 그대로이므로 Layout은 건너뜁니다. Pre-paint가 다시 그릴 대상을 표시하고, Paint는 그 대상의 display item만 다시 기록합니다. Layer 구성이 바뀌지 않으면 Layerize는 Layer를 다시 나누지 않고 기존 Layer의 내용만 갱신합니다(fast path).</li>
<li><strong>Property만 바뀌는 변경</strong> (<code>transform</code>, <code>opacity</code>): 그리기 명령 자체는 그대로이고 property tree node 하나만 바뀝니다. 그래서 Layout과 Paint를 모두 건너뛰고, Pre-paint와 Layerize는 해당 node만 직접 고칩니다(fast path). 단, 이 변경 때문에 Layer 구성 자체가 바뀌면 Layerize는 다시 돌아야 합니다.</li>
<li><strong>Composited animation</strong> (<code>transform</code>, <code>opacity</code> animation): 조건이 맞으면 animation이 아예 cc로 넘어가 compositor thread에서 매 frame 진행됩니다. main thread의 여섯 단계는 하나도 돌지 않습니다. main thread가 무거운 script로 바빠도 이런 animation이 끊기지 않는 이유입니다.</li>
</ul>
<p>Fig. 7은 대표적인 경우를 단순화한 표입니다. 실제로는 어떤 element인지, 이미 별도 Layer인지 등에 따라 다시 도는 단계가 달라질 수 있습니다. 그래도 &quot;<strong>변경이 pipeline의 뒤쪽에서 들어올수록 싸다</strong>&quot;는 큰 흐름은 같습니다.</p>
<hr />
<h2 id="정리">정리</h2>
<ul>
<li>Blink는 renderer process의 <strong>main thread</strong>에서 DOM을 <strong>cc::Layer 목록과 cc property tree</strong>로 바꾼다.</li>
<li><strong>Style</strong>은 각 element의 최종 CSS 값(ComputedStyle)을, <strong>Layout</strong>은 각 box의 위치와 크기(Fragment tree)를 정한다.</li>
<li><strong>Pre-paint</strong>는 transform, clip, effect, scroll <strong>네 가지 property tree</strong>를 만든다. 이 tree 덕분에 바뀐 node만 고칠 수 있고, cc도 같은 구조를 쓴다.</li>
<li><strong>Paint</strong>는 pixel이 아니라 <strong>그리기 명령(display item)</strong> 을 기록하고, 같은 property tree state끼리 <strong>paint chunk</strong>로 묶는다.</li>
<li><strong>Layerize</strong>는 paint chunk를 가능한 한 적은 <strong>cc::Layer</strong>로 합치고, 결과를 <strong>commit</strong>으로 cc에 넘긴다.</li>
<li>매 frame 모든 단계가 도는 것이 아니라, <strong>바뀐 내용에 따라 필요한 단계만</strong> 다시 돈다.</li>
</ul>
<h2 id="다음-편-예고">다음 편 예고</h2>
<p>2편에서는 <strong>cc단으로 넘어간 Layer를 cc가 받아서 하는 일을 다룹니다</strong>. Layer를 tile로 나눠 raster하는 과정, main thread 없이 스크롤과 animation을 처리하는 방법, 그리고 실질적인 그래픽을 그려내는 Chromium 내부 컴포넌트인 <strong>viz</strong>로 보낼 CompositorFrame을 만드는 과정입니다.</p>
<h2 id="참고-자료">참고 자료</h2>
<ul>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/platform/graphics/paint/README.md">Platform paint README</a>: paint artifact, property tree, PaintArtifactCompositor</li>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/core/paint/README.md">Core paint README</a>: Pre-paint, paint invalidation, compositing 알고리즘</li>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/core/layout/README.md">Core layout README</a>: Layout tree와 fragment</li>
<li><a href="https://developer.chrome.com/docs/chromium/renderingng-architecture">RenderingNG architecture</a>: Chromium 렌더링 구조 전반</li>
<li><a href="https://developer.chrome.com/docs/chromium/renderingng-data-structures">Key data structures in RenderingNG</a>: property tree, fragment tree 등 핵심 자료구조</li>
</ul>