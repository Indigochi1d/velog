<p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/13caaead-da9f-4f99-8a66-b62dbaf0ab00/image.png" /></p>
<blockquote>
<p><strong>Chromium Rendering Pipeline 시리즈</strong></p>
<ol>
<li>Blink — DOM이 Layer가 되기까지</li>
<li><strong>cc — Layer가 Frame이 되기까지 (이번 글)</strong></li>
<li>Viz — Frame이 화면에 나오기까지</li>
</ol>
<p>이번 글은 renderer process의 compositor thread에서 cc가 Blink의 Layer를 받아 CompositorFrame으로 만들어 Viz에 보내기까지를 다룹니다.</p>
</blockquote>
<hr />
<h2 id="0-전체-그림에서-어디쯤인가">0. 전체 그림에서 어디쯤인가</h2>
<p><img alt="Fig. 1. 시리즈 전체 구조. 이번 글은 cc 줄을 다룬다." src="https://velog.velcdn.com/images/indigochi1d/post/4f38f20b-ff1c-4367-a7a8-88c47359a473/image.png" /></p>
<p>1편에서 Blink는 DOM을 <strong>cc::Layer 목록과 cc property tree</strong>로 바꾸고, 그 결과를 <strong>commit</strong>으로 넘기는 데서 끝났습니다. 이번 글은 그 commit을 받는 쪽, Fig. 1의 가운데 줄인 <strong>cc</strong>를 다룹니다.</p>
<p>cc는 <strong>Chromium Compositor</strong>의 약자입니다. renderer process 안에서 main thread와 별개인 <strong>compositor thread</strong>에서 돌아갑니다. 브라우저 UI도 같은 cc를 써서 화면을 만들지만, 이 글에서는 웹 페이지를 그리는 renderer 쪽 cc만 다룹니다.</p>
<p>cc의 일은 오른쪽 위에서 commit을 받는 데서 시작해, 왼쪽 아래에서 <strong>CompositorFrame</strong>을 Viz로 보내는 데서 끝납니다.</p>
<hr />
<h2 id="1-cc가-하는-일">1. cc가 하는 일</h2>
<p><img alt="Fig. 2. cc의 여섯 단계와 각 단계가 만들어내는 결과물." src="https://velog.velcdn.com/images/indigochi1d/post/556735c9-65a2-4187-92cc-aeda966b58d5/image.png" /></p>
<p>cc가 하는 일을 한 문장으로 줄이면 이렇습니다.</p>
<blockquote>
<p><strong>cc는 Blink가 넘긴 Layer를 pixel로 만들고, 화면 어디에 어떻게 놓일지 계산해 CompositorFrame으로 Viz에 보낸다.</strong></p>
</blockquote>
<p>Fig. 2는 이 과정을 여섯 단계로 나눈 것입니다.</p>
<table>
<thead>
<tr>
<th>단계</th>
<th>하는 일</th>
<th>결과물</th>
</tr>
</thead>
<tbody><tr>
<td>Commit</td>
<td>main thread가 넘긴 상태를 받는다</td>
<td>Pending tree</td>
</tr>
<tr>
<td>Tile management</td>
<td>무엇부터 raster할지 정한다</td>
<td>Tile 우선순위</td>
</tr>
<tr>
<td>Raster</td>
<td>그리기 명령을 pixel로 바꾼다</td>
<td>Raster된 tile (GPU texture)</td>
</tr>
<tr>
<td>Activate</td>
<td>새 tree를 화면에 쓸 tree로 바꾼다</td>
<td>Active tree</td>
</tr>
<tr>
<td>Draw</td>
<td>이번 frame의 내용을 정리한다</td>
<td>CompositorFrame</td>
</tr>
<tr>
<td>Submit</td>
<td>frame을 Viz로 보낸다</td>
<td>Viz에 도착한 frame</td>
</tr>
</tbody></table>
<p>1편의 Blink와 가장 큰 차이는 <strong>cc가 main thread 밖에서 돈다</strong>는 점입니다. 그래서 JavaScript가 main thread를 오래 붙잡고 있어도 cc는 이미 받은 Layer로 계속 frame을 만들 수 있습니다. 이 성질이 어떤 의미인지는 4절에서 다시 이어 나갈 예정입니다.</p>
<p><img alt="" src="https://velog.velcdn.com/images/indigochi1d/post/f7590076-ac78-408a-a3bd-313469035728/image.png" /></p>
<hr />
<h2 id="2-commit과-두-개의-tree">2. Commit과 두 개의 tree</h2>
<p><img alt="Fig. 3. Commit은 Blink의 Layer를 pending tree로 옮기고, activation은 그 tree를 화면에 쓰이는 tree로 만든다." src="https://velog.velcdn.com/images/indigochi1d/post/6ef3a9d6-505c-42c0-9603-e85979394f92/image.png" /></p>
<p>Fig. 3은 main thread(왼쪽)와 compositor thread(오른쪽)가 한 frame을 주고받는 순서입니다.</p>
<p><strong>① Begin frame.</strong> 시작은 cc 쪽입니다. cc의 scheduler(<code>cc::Scheduler</code>)는 Viz에서 오는 박자 신호(BeginFrame, 3편에서 다룹니다)에 맞춰, 새 내용이 필요하면 main thread에 <strong>BeginMainFrame</strong>을 보냅니다.</p>
<p><strong>② Lifecycle.</strong> BeginMainFrame을 받은 Blink는 <code>requestAnimationFrame</code> callback을 실행하고, 1편에서 본 Style부터 Layerize까지의 lifecycle을 돌립니다.</p>
<p><strong>③ Commit.</strong> Blink는 lifecycle의 결과를 <strong>commit state</strong>라는 snapshot으로 묶어 compositor thread에 넘깁니다. cc는 이 snapshot으로 <strong>pending tree</strong>를 만듭니다. 예전에는 commit 동안 main thread가 멈춰서 기다렸지만, 지금은 대부분 snapshot만 넘기고 곧바로 다음 일로 넘어갑니다(Fig. 3의 &quot;Next main frame&quot;).</p>
<p><strong>④ Raster.</strong> pending tree의 내용은 아직 pixel이 아닙니다. 1편에서 본 것처럼 Layer에는 그리기 명령만 들어 있으므로, 이를 pixel로 바꾸는 raster가 필요합니다(3절).</p>
<p><strong>⑤ Activate.</strong> 필요한 raster가 끝나면 pending tree는 <strong>active tree</strong>가 됩니다. 이후 화면에 그려지는 것은 항상 active tree입니다.</p>
<p>여기서 tree를 둘로 나눈 이유가 중요합니다. 한 번의 commit에 담긴 변경, 예를 들어 어떤 box의 이동과 다른 box의 색 변경은 <strong>화면에 동시에</strong> 나타나야 합니다. 그런데 raster는 시간이 걸립니다. 그래서 cc는 새 내용을 pending tree에 모아 raster가 다 끝날 때까지 기다리고, 그동안은 이전의 완성된 active tree로 계속 화면을 그립니다. raster가 다 되면 한 번에 바꿔 끼웁니다(activation). 덕분에 반쯤 그려진 frame이 화면에 나오지 않습니다.</p>
<hr />
<h2 id="3-tile과-raster">3. Tile과 Raster</h2>
<p><img alt="Fig. 4. cc는 Layer를 tile로 나누고, viewport에 가까운 tile부터 raster한다." src="https://velog.velcdn.com/images/indigochi1d/post/9af8cc02-2851-4628-8601-dee99ba78461/image.png" /></p>
<p>Layer는 화면보다 훨씬 클 수 있습니다. 긴 문서 전체가 하나의 Layer일 수도 있습니다. 이걸 한 번에 pixel로 만들면 시간과 memory가 너무 많이 듭니다. 그래서 cc는 Layer를 일정한 크기의 <strong>tile</strong>로 나눕니다(Fig. 4).</p>
<p>tile을 관리하는 <code>TileManager</code>는 각 tile이 <strong>얼마나 빨리 보일지</strong>를 기준으로 우선순위를 매깁니다.</p>
<ul>
<li><strong>Visible</strong> (초록): 지금 viewport(파란 테두리) 안에 있는 tile입니다. 이 tile들이 없으면 화면을 그릴 수 없으므로 가장 먼저 raster합니다. pending tree가 activate되려면 이 tile들이 준비되어 있어야 합니다.</li>
<li><strong>Near</strong> (보라): viewport 바로 바깥의 tile입니다. 곧 스크롤되어 들어올 가능성이 높으므로 미리 raster해 둡니다.</li>
<li><strong>Far</strong> (점선): 멀리 있는 tile은 당장 raster하지 않습니다. memory를 아끼기 위해서입니다.</li>
</ul>
<p>빠르게 스크롤해서 아직 raster되지 않은 tile이 화면에 들어오면, 잠깐 빈 칸이 보일 수 있습니다. 이를 <strong>checkerboarding</strong>이라고 부릅니다.</p>
<p>raster는 compositor thread가 아니라 별도의 <strong>worker thread</strong>에서 돌아갑니다. compositor thread는 frame을 만드는 일에 집중하고, 무거운 raster는 다른 thread에 맡기는 구조입니다. GPU를 쓸 수 있는 환경에서는 대부분 <strong>GPU raster</strong>를 씁니다. 이때 cc는 pixel을 직접 계산하지 않고, 1편에서 만든 그리기 명령을 GPU process로 보내 GPU가 texture에 그리게 합니다. 이미지 decode도 이 과정에서 별도 작업으로 처리됩니다.</p>
<hr />
<h2 id="4-main-thread-없이-하는-일-스크롤과-animation">4. Main thread 없이 하는 일: 스크롤과 animation</h2>
<p><img alt="Fig. 5. main thread가 바쁜 동안에도 cc는 혼자 스크롤과 animation을 처리할 수 있다." src="https://velog.velcdn.com/images/indigochi1d/post/95bfcf3f-412c-4395-93fe-bf0319943ac9/image.png" /></p>
<p>Fig. 5는 main thread에서 오래 걸리는 JavaScript가 도는 상황입니다. 그동안 Blink는 새 main frame을 만들 수 없습니다(빨간 막대). 하지만 cc는 이미 가진 active tree로 <strong>매 frame 계속 그립니다</strong>(초록 칸).</p>
<p>이게 가능한 이유는 1편에서 본 <strong>property tree</strong> 덕분입니다.</p>
<ul>
<li><strong>스크롤</strong>: 1편에서 scroll offset은 transform tree의 node로 표현된다고 했습니다. 사용자가 스크롤하면 cc는 그 transform node의 값만 바꾸면 됩니다. 이미 raster된 tile을 옮겨 그리기만 하면 되므로 main thread의 도움이 필요 없습니다.</li>
<li><strong>Composited animation</strong>: <code>transform</code>, <code>opacity</code>, <code>filter</code>를 바꾸는 animation도 마찬가지입니다. cc는 매 frame 해당 property tree node의 값을 직접 계산해 바꿉니다. 1편 Fig. 7의 마지막 줄(&quot;composited animation&quot;)이 바로 이 경우입니다.</li>
</ul>
<p>다만 예외가 있습니다. 페이지에 스크롤을 막을 수 있는(<code>passive</code>가 아닌) touch나 wheel event listener가 있으면, cc는 스크롤하기 전에 main thread의 JavaScript가 그 event를 어떻게 처리하는지 기다려야 합니다. 이때는 main thread가 바쁘면 스크롤도 함께 느려집니다.</p>
<hr />
<h2 id="5-draw-compositorframe-만들기">5. Draw: CompositorFrame 만들기</h2>
<p><img alt="Fig. 6. CompositorFrame은 render pass의 목록이고, 각 render pass는 quad의 목록이다." src="https://velog.velcdn.com/images/indigochi1d/post/66b01af8-acb1-4caa-9233-2fb2817af09b/image.png" /></p>
<p>cc의 마지막 일은 <strong>Draw</strong>입니다. 이름과 달리 cc의 Draw는 화면에 pixel을 그리지 않습니다. 대신 &quot;이번 frame에 무엇을 어디에 그려야 하는지&quot;를 정리한 <strong>CompositorFrame</strong>을 만듭니다(Fig. 6).</p>
<p>CompositorFrame은 세 층으로 이루어져 있습니다.</p>
<ul>
<li><strong>CompositorFrame</strong>: 크기, 배율, color space 같은 정보와 render pass 목록을 담습니다.</li>
<li><strong>Render pass</strong>: 하나의 texture에 그려지는 단위입니다. 대부분의 내용은 맨 마지막 <strong>root render pass</strong>에 바로 그려집니다. 하지만 blur filter, mask, 하위 전체에 걸린 opacity처럼 &quot;일단 따로 그린 뒤 효과를 적용해야 하는&quot; 경우에는 별도의 render pass가 만들어집니다. render pass는 의존하는 순서대로 나열되기 때문에 root render pass는 항상 목록의 마지막입니다.</li>
<li><strong>Quad</strong>: 화면에 그릴 사각형 하나입니다. 종류에 따라 이름이 다릅니다.<ul>
<li><code>TileDrawQuad</code>: raster된 tile 하나</li>
<li><code>SolidColorDrawQuad</code>: texture 없이 단색으로 칠하는 영역</li>
<li><code>RenderPassDrawQuad</code>: 다른 render pass의 결과를 가져다 쓰는 quad. Fig. 6에서는 render pass 1의 결과를 가져와 blur를 적용합니다.</li>
<li><code>SurfaceDrawQuad</code>: <strong>다른 client의 frame</strong>을 가리키는 quad. 예를 들어 다른 site의 iframe은 다른 renderer process가 그리기 때문에, 이 frame 안에는 그 자리를 가리키는 표시만 들어갑니다. 실제 내용을 합치는 일은 Viz가 합니다(3편).</li>
</ul>
</li>
</ul>
<p>quad는 pixel을 직접 담지 않고, raster 단계에서 만든 GPU texture를 <strong>참조</strong>합니다. 그래서 CompositorFrame은 크기가 작고, 다른 process로 보내기 쉽습니다.</p>
<p>완성된 CompositorFrame은 <code>AsyncLayerTreeFrameSink</code>를 통해 Viz의 <strong>CompositorFrameSink</strong>로 보내집니다(Submit). 여기서부터는 Viz의 몫입니다.</p>
<hr />
<h2 id="정리">정리</h2>
<ul>
<li>cc는 renderer process의 <strong>compositor thread</strong>에서 Blink의 Layer를 받아 <strong>CompositorFrame</strong>을 만들어 Viz에 보낸다.</li>
<li><strong>Commit</strong>으로 받은 내용은 <strong>pending tree</strong>에 모이고, raster가 끝나면 <strong>active tree</strong>로 바뀐다. 덕분에 한 commit의 변경이 화면에 동시에 나타난다.</li>
<li>Layer는 <strong>tile</strong>로 나뉘고, viewport에 가까운 tile부터 <strong>worker thread</strong>에서 raster된다.</li>
<li>property tree 덕분에 <strong>스크롤과 composited animation은 main thread 없이</strong> cc 혼자 처리할 수 있다.</li>
<li><strong>Draw</strong>는 pixel을 그리는 게 아니라, render pass와 quad로 이루어진 CompositorFrame을 만드는 일이다.</li>
</ul>
<p>한 frame의 흐름을 cc의 scheduler 관점에서 다시 줄이면 이렇습니다. Viz에서 BeginFrame이 오면 cc는 필요할 때 Blink에 BeginMainFrame을 보내고, commit을 받아 raster하고, activate한 뒤, draw해서 frame을 보냅니다. main thread가 늦으면 cc는 새 commit을 기다리지 않고 기존 active tree로 먼저 frame을 보냅니다.</p>
<h2 id="다음-편-예고">다음 편 예고</h2>
<p>3편에서는 CompositorFrame을 받는 <strong>Viz</strong>를 다룹니다. 여러 renderer와 브라우저 UI가 보낸 frame을 하나로 합치는 방법, 화면의 박자에 맞춰 그리는 시점을 정하는 방법, 그리고 합친 frame을 실제 화면에 내보내는 과정입니다.</p>
<h2 id="참고-자료">참고 자료</h2>
<ul>
<li><a href="https://chromium.googlesource.com/chromium/src/+/main/docs/how_cc_works.md">How cc Works</a>: commit, tree, tile, scheduling, CompositorFrame 구조</li>
<li><a href="https://developer.chrome.com/docs/chromium/renderingng-architecture">RenderingNG architecture</a>: Chromium 렌더링 구조 전반</li>
<li><a href="https://developer.chrome.com/docs/chromium/renderingng-data-structures">Key data structures in RenderingNG</a>: property tree, CompositorFrame 등 핵심 자료구조</li>
</ul>