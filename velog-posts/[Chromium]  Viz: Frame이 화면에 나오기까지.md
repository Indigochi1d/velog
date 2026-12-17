<p><img alt="chromium" src="https://velog.velcdn.com/images/indigochi1d/post/83514340-6701-4b8f-a40e-a7edbd6d09dd/image.png" /></p>
<blockquote>
<p><strong>Chromium Rendering Pipeline 시리즈</strong></p>
<ol>
<li>Blink — DOM이 Layer가 되기까지</li>
<li>cc — Layer가 Frame이 되기까지</li>
<li><strong>Viz — Frame이 화면에 나오기까지 (이번 글)</strong></li>
</ol>
<p>이번 글은 GPU process에서 Viz가 여러 곳에서 온 CompositorFrame을 하나로 합쳐 실제 화면에 내보내기까지를 다룹니다.</p>
</blockquote>
<hr />
<h2 id="0-전체-그림에서-어디쯤인가">0. 전체 그림에서 어디쯤인가</h2>
<p><img alt="Fig. 1. 시리즈 전체 구조. 이번 글은 Viz 줄을 다룬다." src="https://velog.velcdn.com/images/indigochi1d/post/ff080df8-f7e9-47a7-94c8-c864b7b43e03/image.png" /></p>
<p>2편에서 cc는 Layer를 raster하고, 그 결과를 <strong>CompositorFrame</strong>으로 묶어 보내는 데서 끝났습니다. 이번 글은 그 frame을 받는 쪽, Fig. 1의 마지막 줄인 <strong>Viz</strong>를 다룹니다.</p>
<p>Viz는 visuals의 줄임말로, <strong>GPU process</strong>에서 돌아갑니다. 지금까지 본 Blink와 cc는 renderer process 하나 안의 이야기였습니다. 하지만 실제 브라우저 창에는 탭의 내용, 다른 site의 iframe, 주소창 같은 브라우저 UI가 함께 보입니다. 이들은 서로 다른 process가 각자 만든 frame입니다. 이 frame들을 모아 <strong>화면 한 장</strong>으로 만드는 것이 Viz의 일입니다.</p>
<hr />
<h2 id="1-viz가-하는-일">1. Viz가 하는 일</h2>
<p><img alt="Fig. 2. Viz의 여섯 단계와 각 단계가 만들어내는 결과물." src="https://velog.velcdn.com/images/indigochi1d/post/f5e90fba-6ed2-41a2-8cc0-15fd58619c3c/image.png" /></p>
<p>Viz가 하는 일을 한 문장으로 줄이면 이렇습니다.</p>
<blockquote>
<p><strong>Viz는 여러 client가 보낸 frame을 모아 창 하나에 한 장으로 합치고, 화면의 박자에 맞춰 내보낸다.</strong></p>
</blockquote>
<p>여기서 <strong>client</strong>는 frame을 보내는 쪽을 말합니다. 탭마다 있는 renderer의 cc, 브라우저 UI의 compositor 등이 모두 Viz의 client입니다.</p>
<table>
<thead>
<tr>
<th>단계</th>
<th>하는 일</th>
<th>결과물</th>
</tr>
</thead>
<tbody><tr>
<td>Receive</td>
<td>client들의 frame을 받는다</td>
<td>Surface</td>
</tr>
<tr>
<td>Schedule</td>
<td>언제 그릴지 정한다</td>
<td>그리는 시점</td>
</tr>
<tr>
<td>Aggregate</td>
<td>모든 surface를 하나로 합친다</td>
<td>AggregatedFrame</td>
</tr>
<tr>
<td>Overlay</td>
<td>display hardware에 맡길 quad를 고른다</td>
<td>Overlay 후보</td>
</tr>
<tr>
<td>Draw</td>
<td>나머지 quad를 그린다</td>
<td>화면용 buffer</td>
</tr>
<tr>
<td>Present</td>
<td>buffer를 화면에 내보낸다</td>
<td>화면의 pixel + feedback</td>
</tr>
</tbody></table>
<p>Viz 안에서도 일은 두 thread로 나뉩니다. frame을 받고 합치고 무엇을 그릴지 정하는 일은 Viz의 compositor thread가, 실제 GPU 명령을 실행하는 일은 GPU process의 GPU thread가 맡습니다. 이 구분은 5절에서 다시 나옵니다.</p>
<hr />
<h2 id="2-surface와-aggregation">2. Surface와 Aggregation</h2>
<p><img alt="Fig. 3. SurfaceAggregator는 모든 client의 frame을 창 하나당 frame 하나로 합친다." src="https://velog.velcdn.com/images/indigochi1d/post/3e7ef6f3-d2a5-4498-81a1-071e818d7b50/image.png" /></p>
<p>client는 각자 Viz와 연결된 <strong>CompositorFrameSink</strong>를 하나씩 가지고, 이를 통해 frame을 보냅니다. Viz는 받은 frame을 <strong>Surface</strong>에 저장합니다. Surface는 &quot;어떤 client가 보낸 최신 frame&quot;이라고 생각하면 됩니다. 각 surface는 <strong>SurfaceId</strong>로 구분되는데, SurfaceId는 어느 client인지(FrameSinkId)와 그 client의 몇 번째 크기·배율 상태인지(LocalSurfaceId)를 합친 값입니다.</p>
<p>이제 2편 마지막에 나온 <strong>SurfaceDrawQuad</strong>가 등장합니다. Fig. 3 왼쪽을 보면 frame들이 서로를 가리키고 있습니다.</p>
<ul>
<li>브라우저 UI의 frame에는 toolbar 같은 자기 내용과 함께, 탭이 들어갈 자리에 <strong>SurfaceDrawQuad</strong>가 있습니다. 이 quad는 &quot;여기에 탭 renderer의 surface를 그려라&quot;라는 뜻입니다.</li>
<li>탭의 frame에도 다른 site의 iframe이 들어갈 자리에 SurfaceDrawQuad가 있습니다. 그 iframe은 다른 renderer process가 그리기 때문입니다.</li>
</ul>
<p>이렇게 frame들은 서로를 <strong>embed</strong>하는 관계로 이어집니다. 각 client는 자기 내용만 그리고, 다른 client의 내용은 &quot;그 자리&quot;만 표시해 둡니다.</p>
<p><strong>SurfaceAggregator</strong>는 창의 맨 위 surface(브라우저 UI)에서 시작해 SurfaceDrawQuad를 만날 때마다 그 quad를 가리키는 surface의 내용으로 바꿔 끼웁니다. 이를 끝까지 반복하면 Fig. 3 오른쪽처럼 <strong>창 하나에 frame 하나</strong>, 즉 <strong>AggregatedFrame</strong>이 됩니다. 이때 SurfaceAggregator는 이전 frame과 비교해 실제로 바뀐 영역(damage)도 함께 계산합니다. 바뀐 곳이 없으면 다시 그릴 필요도 없습니다.</p>
<hr />
<h2 id="3-언제-그릴까-beginframe과-scheduling">3. 언제 그릴까: BeginFrame과 scheduling</h2>
<p><img alt="Fig. 4. Viz는 BeginFrame으로 박자를 맞추고, frame이 모두 도착하거나 시간이 다 되면 그린다." src="https://velog.velcdn.com/images/indigochi1d/post/6b245b68-0122-4fbf-b202-06e88b8f2dad/image.png" /></p>
<p>client가 많다 보니 &quot;언제 그릴지&quot;를 정하는 것도 Viz의 중요한 일입니다. 아무 때나 그리면 어떤 client는 늦게 도착해서 한 박자씩 밀리고, 너무 자주 그리면 화면 갱신 주기보다 많은 일을 하게 됩니다. Fig. 4는 이 박자가 맞춰지는 순서입니다.</p>
<ol>
<li><strong>VSync</strong>: Viz의 <strong>BeginFrameSource</strong>는 화면의 갱신 주기(vsync)에 맞춰 client들에게 <strong>BeginFrame</strong>을 보냅니다. 2편에서 cc의 scheduler가 기다리던 신호가 바로 이것입니다.</li>
<li><strong>Produce</strong>: BeginFrame을 받은 client들은 각자 frame을 만듭니다(2편의 내용).</li>
<li><strong>Submit</strong>: 만든 frame을 CompositorFrameSink로 보내면, Viz는 해당 surface에 최신 frame으로 저장합니다.</li>
<li><strong>Deadline</strong>: <strong>DisplayScheduler</strong>는 이번 박자에 올 것으로 예상한 frame이 모두 도착했는지 지켜봅니다. 모두 도착하거나 정해진 시간(deadline)이 지나면 기다림을 멈춥니다.</li>
<li><strong>Draw</strong>: <strong>Display</strong>가 aggregate, draw, present를 차례로 실행합니다(4~6절).</li>
<li><strong>Feedback</strong>: frame이 실제로 화면에 나온 뒤, Viz는 client들에게 <strong>presentation feedback</strong>을 보냅니다. 언제 화면에 나왔는지 알려주고, 더 이상 쓰지 않는 resource를 돌려줍니다.</li>
</ol>
<p>deadline이 있기 때문에 한 client가 늦어도 창 전체가 멈추지 않습니다. 늦은 client의 자리에는 그 client가 이전에 보낸 frame이 그대로 쓰입니다.</p>
<hr />
<h2 id="4-overlay-일부-quad는-hardware에-맡긴다">4. Overlay: 일부 quad는 hardware에 맡긴다</h2>
<p><img alt="Fig. 5. Overlay processing은 일부 quad를 display hardware에 바로 넘긴다." src="https://velog.velcdn.com/images/indigochi1d/post/d9a47ab4-b9eb-42fe-8b9d-c0dc8271b07e/image.png" /></p>
<p>AggregatedFrame의 quad를 모두 GPU로 하나의 buffer에 그리는 것이 기본입니다. 하지만 요즘 display hardware는 여러 장의 이미지를 겹쳐서 내보내는 <strong>plane</strong>을 여러 개 가지고 있습니다. Viz는 이를 활용해 일부 quad를 GPU로 그리지 않고 <strong>overlay plane</strong>에 그대로 올립니다(Fig. 5).</p>
<p>대표적인 대상은 <strong>video</strong>입니다. 이미 decode된 video frame을 다시 GPU로 다른 내용과 합쳐 그리는 대신, display hardware가 직접 겹쳐 보여주게 하면 GPU 작업과 memory 이동이 크게 줄고 전력도 아낄 수 있습니다. 어떤 quad를 overlay로 올릴지는 <strong>overlay processor</strong>가 platform별 조건(위치, 크기, 형식, 회전 등)을 보고 정합니다. 올리지 못한 나머지 quad는 primary plane에 GPU로 그립니다.</p>
<p>video가 overlay까지 가는 길에서는 &quot;복사를 얼마나 줄이는가&quot;가 중요합니다. 예를 들어 Windows에서는 video decoder가 만든 texture를 복사 없이 그대로 넘기는 zero-copy 경로가 기본이고, 문제가 있는 driver에서만 GPU driver bug workaround로 이를 끕니다. 이 on/off를 제어하던 command-line switch가 workaround와 같은 일을 중복으로 하고 있어서 하나로 정리된 적도 있습니다(<a href="https://chromium-review.googlesource.com/c/chromium/src/+/8487825">crrev.com/c/8487825</a>).</p>
<hr />
<h2 id="5-draw와-platform-추상화">5. Draw와 platform 추상화</h2>
<p><img alt="Fig. 6. Viz는 platform별 차이를 하나의 interface 뒤에 감춘다." src="https://velog.velcdn.com/images/indigochi1d/post/3b908e1a-647b-492e-a8a7-8e095259cd28/image.png" /></p>
<p>overlay로 가지 않은 quad는 <strong>SkiaRenderer</strong>가 Skia를 이용해 그립니다. Viz는 Windows, macOS, Linux, ChromeOS, Android 등 여러 platform과 OpenGL, Vulkan 같은 여러 GPU API 위에서 돌아야 합니다. 그래서 Fig. 6처럼 코드를 둘로 나눕니다.</p>
<ul>
<li><strong>Platform-agnostic</strong> (왼쪽, <code>viz/service/display</code>): <code>Display</code>, <code>SkiaRenderer</code>, <code>SkiaOutputSurface</code>는 어떤 platform에서든 같은 코드입니다.</li>
<li><strong>Platform-specific</strong> (오른쪽, <code>viz/service/display_embedder</code>): 실제로 buffer를 만들고 화면에 내보내는 <code>SkiaOutputDevice</code>, buffer와 overlay plane을 관리하는 <code>OutputPresenter</code>는 platform마다 다른 구현을 씁니다.</li>
</ul>
<p>두 쪽 사이의 경계가 <code>SkiaOutputSurface</code>입니다. 1절에서 말한 두 thread도 이 경계에서 나뉩니다. SkiaRenderer는 Viz의 compositor thread에서 그리기 명령을 기록하고, 실제 GPU 명령은 GPU thread에서 실행됩니다.</p>
<p>공통 코드가 platform을 직접 알지 못하므로, platform 쪽은 자기가 무엇을 할 수 있는지를 <strong>Capabilities</strong>라는 값의 묶음으로 알려줍니다. 예를 들어 화면용 buffer를 Viz가 직접 할당하는지(<code>renderer_allocates_images</code>), 어떤 형식을 지원하는지 같은 정보입니다. 공통 코드는 platform 이름 대신 이 값을 보고 동작을 정합니다.</p>
<p>이런 값은 시간이 지나며 구조가 바뀌면 역할이 겹치기도 합니다. 예를 들어 <code>supports_surfaceless</code>라는 값은 화면 출력 방식이 바뀐 뒤로 <code>renderer_allocates_images</code>와 같은 의미만 남게 되어 정리되었습니다(<a href="https://chromium-review.googlesource.com/c/chromium/src/+/8348446">crrev.com/c/8348446</a>). 공통 코드와 platform 코드 사이의 약속이 단순할수록 새 platform을 붙이거나 동작을 바꾸기 쉬워집니다.</p>
<hr />
<h2 id="6-present-이후-buffer는-언제-놓아줄-수-있나">6. Present 이후: buffer는 언제 놓아줄 수 있나</h2>
<p><img alt="Fig. 7. buffer는 다음 swap 시도가 아니라 다음 성공한 swap까지 화면에 남는다." src="https://velog.velcdn.com/images/indigochi1d/post/ddd36834-e2d5-4d3c-9800-5b2965d34914/image.png" /></p>
<p>그린 buffer를 화면에 내보내는 것을 <strong>swap</strong>(또는 present)이라고 합니다. swap이 끝나면 platform은 결과를 알려줍니다. 성공하면 <code>SWAP_ACK</code>, 실패하면 그 밖의 값입니다.</p>
<p>여기서 쉽게 놓치는 점이 하나 있습니다. <strong>swap이 실패하면 화면은 바뀌지 않습니다.</strong> Fig. 7을 보면 Swap 1이 성공해 buffer A가 화면에 올라갔고, Swap 2는 실패했습니다. 그러면 buffer B는 화면에 한 번도 나오지 않고, 화면에는 <strong>여전히 buffer A</strong>가 남아 있습니다. A는 Swap 3이 성공해 C로 바뀔 때까지 display가 계속 읽고 있습니다.</p>
<p>그래서 &quot;이전 frame의 buffer는 다음 swap 때 놓아준다&quot;는 단순한 규칙은 틀릴 수 있습니다. 올바른 규칙은 &quot;<strong>화면에 있는 buffer는 다음에 성공한 swap이 대체할 때까지 놓아주지 않는다</strong>&quot;입니다. overlay plane에 올린 buffer도 마찬가지입니다. 이 차이를 놓치면 display가 아직 읽고 있는 buffer를 해제하는 문제가 생길 수 있습니다. 실제로 Viz의 overlay buffer 처리에서 이 경우를 바로잡는 변경이 진행 중입니다(<a href="https://chromium-review.googlesource.com/c/chromium/src/+/8448731">crrev.com/c/8448731</a>, 글 작성 시점 기준 리뷰 중).</p>
<p>화면 출력은 마지막 단계지만, 무엇이 언제 화면에 있는지를 정확히 따라가야 하는 섬세한 단계이기도 합니다.</p>
<hr />
<h2 id="정리">정리</h2>
<ul>
<li>Viz는 <strong>GPU process</strong>에서 여러 <strong>client</strong>(renderer의 cc, 브라우저 UI)가 보낸 frame을 받는다.</li>
<li>받은 frame은 <strong>Surface</strong>에 저장되고, frame들은 <strong>SurfaceDrawQuad</strong>로 서로를 embed한다.</li>
<li><strong>SurfaceAggregator</strong>는 이 관계를 따라가며 창 하나당 <strong>AggregatedFrame</strong> 하나로 합친다.</li>
<li><strong>BeginFrame</strong>으로 client들과 박자를 맞추고, <strong>DisplayScheduler</strong>가 frame이 다 오거나 deadline이 되면 그린다.</li>
<li>video 같은 일부 quad는 <strong>overlay plane</strong>으로 바로 보내고, 나머지는 <strong>SkiaRenderer</strong>가 그린다.</li>
<li>platform별 차이는 <strong>SkiaOutputSurface</strong> 뒤에 감추고, platform은 <strong>Capabilities</strong>로 자신을 설명한다.</li>
<li>swap이 실패하면 화면은 그대로이므로, buffer는 <strong>다음 성공한 swap</strong>까지 살아 있어야 한다.</li>
</ul>
<h2 id="시리즈를-마치며">시리즈를 마치며</h2>
<p>세 편에 걸쳐 웹 페이지 한 장이 화면에 나오는 길을 따라왔습니다.</p>
<ul>
<li><strong>Blink</strong>는 main thread에서 DOM을 Layer와 property tree로 바꾸고,</li>
<li><strong>cc</strong>는 compositor thread에서 Layer를 raster해 CompositorFrame으로 만들고,</li>
<li><strong>Viz</strong>는 GPU process에서 모든 frame을 합쳐 화면에 내보냅니다.</li>
</ul>
<p>각 단계가 앞 단계의 결과물만 받아 자기 일을 하도록 나뉘어 있기 때문에, main thread가 바빠도 스크롤이 부드럽고, 여러 process가 그린 내용이 한 화면에 자연스럽게 합쳐집니다.</p>
<h2 id="참고-자료">참고 자료</h2>
<ul>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/components/viz/README.md">//components/viz README</a>: Viz의 구성 요소와 디렉터리 구조</li>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/services/viz/README.md">//services/viz README</a>: Viz service 개요</li>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/docs/how_cc_works.md">How cc Works</a>: CompositorFrame, render pass, quad (2편과 이어지는 부분)</li>
<li><a href="https://developer.chrome.com/docs/chromium/renderingng-architecture">RenderingNG architecture</a>: Chromium 렌더링 구조 전반</li>
</ul>
<p>이 글에서 링크한 변경 중 일부는 글쓴이가 Viz 코드를 공부하며 직접 작업한 것입니다. 
아래의 링크는 글쓴이가 Chromium의 viz부분에 기여한 부분들입니다.</p>
<ul>
<li><a href="https://chromium-review.googlesource.com/c/chromium/src/+/8348446">crrev.com/c/8348446</a>: <code>Capabilities::supports_surfaceless</code> 정리</li>
<li><a href="https://chromium-review.googlesource.com/c/chromium/src/+/8448731">crrev.com/c/8448731</a>: swap 실패 시 화면에 남은 overlay를 해제하지 않도록 수정</li>
<li><a href="https://chromium-review.googlesource.com/c/chromium/src/+/8487825">crrev.com/c/8487825</a>: 중복된 zero-copy video switch 정리</li>
</ul>