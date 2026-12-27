<blockquote>
<p><strong>Today I Learned</strong>
<strong>2026.12.23</strong></p>
<p>이번 글은 ros2의 Lifecycle composition에 대해 적은 글이다.</p>
</blockquote>
<p>오늘은 ros2의 Lifecycle composition에 대해 공부했던 것을 적어볼 것이다. 이름부터 뭔가 거창해보이지만(<del>영어라 그런건 아님</del>) 사실은 ros2의 분산 시스템에서 노드들이 어떻게 켜지고 꺼져야하는지 그리고 그들이 상관관계를 의미한다.</p>
<h2>1. ROS 노드를 켜는 순간에 대하여</h2>
<p> 지금까지는 CLI로 단일 노드 혹은 최대 3개의 노드를 켜가며 입출력을 관찰했다. 명령어 한번 입력에 출력이 나오며 ros2의 동작들을 익혀나갔다. 하지만 실제 환경에서는 순서가 지켜져야할 종류의 노드가 있다. 즉, 노드들 간에는 의존관계가 반드시 존재한다.
  의존관계 중 하나로 예를 들어 제어 노드가 센서노드보다 먼저 뜨면, 준비 안된 값으로 움직일 수 있다는 예시를 들 수 있다. 시뮬레이션 상황이면 &quot;아 뭐야&quot; 하고 고치고 넘어갈 수 있지만 30kg이 넘는 실물로봇이 잘못 제어된다면 인명 피해와 재산 피해(...)로 이어질 수 있어 위험하다. 그래서 우리는 노드들의 켜지는 순서들을 제어해내야만 한다.</p>
<h2>2. 사용되는 방법과 코드</h2>
<p><img alt="image" src="https://velog.velcdn.com/images/indigochi1d/post/aaa89856-e357-4169-972a-4aaba80f5970/image.png" />
노드의 순서를 제어하기 위해서는 순서대로 끄고 켜야한다. 그 방법으로 ROS2에서는 <strong>4가지 상태</strong>와 <strong>5가지의 전이</strong>로 규정하며 순서의 의존성을 해결하고 있었다.</p>
<pre><code class="language-cpp">from rclpy.lifecycle import LifecycleNode, TransitionCallbackReturn

class LifecycleTalker(LifecycleNode):
    def __init__(self):
        super().__init__(&quot;lifecycle_talker&quot;)
        self.pub = None
        self.timer = None
        self.count = 0
        print(&quot;READY node=lifecycle_talker state=unconfigured&quot;, flush=True)
    def on_configure(self, state):
        self.pub = self.create_lifecycle_publisher(String, &quot;lifecycle_chatter&quot;, 10)
        self.timer = self.create_timer(0.2, self.tick)
        print(&quot;STATE inactive&quot;, flush=True)
        return TransitionCallbackReturn.SUCCESS
    def on_activate(self, state):
        print(&quot;STATE active&quot;, flush=True)
        return super().on_activate(state)
    def on_deactivate(self, state):
        print(&quot;STATE inactive&quot;, flush=True)
        return super().on_deactivate(state)
    
      //and some omitted codes!!
</code></pre>
<p><code>LifecycleTalker</code>는 <code>LifecycleNode</code>를 상속 받는다. 그럼 <code>LifecycleNode</code>는 <code>Node</code>를 상속할까?</p>
<pre><code class="language-cpp">// rclpy/lifecycle/node.py &gt; LifecycleNode
class LifecycleNode(LifecycleNodeMixin, Node):
    &quot;&quot;&quot;
    A ROS 2 managed node.

    This class extends Node with the methods provided by LifecycleNodeMixin.
    Methods in LifecycleNodeMixin override the ones in Node.
    &quot;&quot;&quot;

    def __init__(self, node_name, *, enable_communication_interface: bool = True, **kwargs):
        &quot;&quot;&quot;
        Create a lifecycle node.

        See rclpy.lifecycle.LifecycleNodeMixin.__init__() and rclpy.node.Node()
        for the documentation of each parameter.
        &quot;&quot;&quot;
        Node.__init__(self, node_name, **kwargs)
        LifecycleNodeMixin.__init__(
            self,
            enable_communication_interface=enable_communication_interface)
</code></pre>
<p><strong>맞다!</strong> <code>LifecycleNode</code> 의 구현을 보면 <code>Node</code>를 상속 받고 있는 것을 볼 수 있다. 즉, <code>Node</code> + 노드 상태를 담은 클래스라고 할 수 있다. </p>
<h2>3. 상태를 전이시켜보기</h2>
<p>이제 직접 상태를 바꿔보자. 노드를 켜면 일단 <code>unconfigured</code>로 시작한다.</p>
<pre><code class="language-bash">python3 lifecycle_talker.py
# READY node=lifecycle_talker state=unconfigured
</code></pre>
<p>다른 터미널에서 지금 상태와 할 수 있는 전이를 물어볼 수 있다.</p>
<pre><code class="language-bash">ros2 lifecycle get /lifecycle_talker    # unconfigured [1]
ros2 lifecycle list /lifecycle_talker   # - configure [1]  - shutdown [5]
</code></pre>
<p>지금 갈 수 있는 길은 <code>configure</code>랑 <code>shutdown</code> 두 개뿐이다. 그럼 차례대로 밟아보자.</p>
<p><strong>configure: 준비만 한다</strong></p>
<pre><code class="language-bash">ros2 lifecycle set /lifecycle_talker configure   # → inactive [2]
</code></pre>
<p><code>on_configure()</code>가 불리면서 Publisher와 0.2초 타이머가 만들어진다. <code>ros2 topic info</code>를 쳐보면 Publisher count도 1로 잡힌다. 근데 <code>ros2 topic echo /lifecycle_chatter</code>를 켜보면 <strong>아무것도 안 온다.</strong> 토픽은 있는데 메시지는 없는 거다. Publisher가 아직 비활성 상태라 <code>tick()</code> 안의 <code>self.pub.is_activated</code> 조건이 거짓이기 때문이다. 재밌는 건 타이머 자체는 이때도 돌고 있다는 거다. 타이머는 Lifecycle 상태를 모르기 때문에, 발행을 막는 건 결국 Publisher의 활성화 여부다.</p>
<p><strong>activate: 이제 진짜 일한다</strong></p>
<pre><code class="language-bash">ros2 lifecycle set /lifecycle_talker activate    # → active [3]
</code></pre>
<pre><code class="language-yaml">data: lifecycle 1
---
data: lifecycle 2
---
</code></pre>
<p>이제서야 메시지가 5Hz로 나온다. 여기서 1장의 얘기가 풀린다. 센서 노드, 제어 노드를 전부 <code>configure</code>까지만 해서 준비시켜 두고, 준비가 다 끝난 걸 확인한 다음 순서대로 <code>activate</code>를 하면 제어 노드가 준비 안 된 값으로 움직일 일이 없다. <strong>자원 준비(configure)와 기능 활성화(activate)를 분리한 게</strong> Lifecycle의 핵심이다.</p>
<p><strong>deactivate → cleanup: 멈추고, 치운다</strong></p>
<pre><code class="language-bash">ros2 lifecycle set /lifecycle_talker deactivate  # → inactive [2]
ros2 lifecycle set /lifecycle_talker cleanup     # → unconfigured [1]
</code></pre>
<p><code>deactivate</code>하면 발행이 멈추지만 Publisher와 타이머는 그대로 있다. 다시 <code>activate</code>하면 카운터도 이어서 올라간다. 일시정지인 거다. 진짜로 자원을 치우는 건 <code>cleanup</code>이고, <code>on_cleanup()</code>에서 타이머와 Publisher를 지운다. 그래도 노드는 살아 있다.</p>
<p>그럼 순서를 건너뛰면 어떻게 될까?</p>
<pre><code class="language-bash"># unconfigured 상태에서 바로
ros2 lifecycle set /lifecycle_talker activate
</code></pre>
<p>안 된다. 허용되지 않은 전이라고 거절당하고 상태는 <code>unconfigured</code> 그대로다. 준비도 안 했는데 일부터 시작하는 건 상태 머신이 아예 막아준다. 30kg짜리 로봇한테 꼭 필요한 깐깐함이다.</p>
<p>근데 이 <code>ros2 lifecycle set</code>은 어떻게 내 노드한테 도착하는 걸까? <code>ros2 service list</code>를 쳐보면 나는 <code>create_service()</code>를 한 번도 안 했는데 이런 서비스들이 있다.</p>
<pre><code class="language-text">/lifecycle_talker/change_state
/lifecycle_talker/get_state
/lifecycle_talker/get_available_transitions
...
</code></pre>
<p>2장에서 본 것처럼 <code>super().__init__()</code>을 부르는 순간 <code>LifecycleNodeMixin</code>이 이 관리용 서비스들을 알아서 만들어준다. CLI는 결국 이 서비스를 호출하는 거고, 요청을 받은 상태 머신이 내가 오버라이딩한 <code>on_configure()</code> 같은 콜백을 불러준다. 부모가 <code>self.on_configure</code>를 등록할 때 <code>self</code>가 자식 클래스 객체니까 자식 쪽 메서드가 등록되는 거다. 객체지향 다시 공부한 보람이 있다(?).</p>
<p>그럼 아래의 경우는 어떨까?</p>
<pre><code class="language-python">def on_activate(self, state):
    print(&quot;STATE active&quot;, flush=True)
    return TransitionCallbackReturn.SUCCESS   # super() 호출 대신
</code></pre>
<p><code>super().on_activate(state)</code> 대신 그냥 SUCCESS만 돌려주면, <code>ros2 lifecycle get</code>으로 보면 상태는 분명 <code>active</code>인데 <strong>메시지가 안 나온다.</strong> 관리형 Publisher를 실제로 활성화하는 일은 부모의 <code>on_activate()</code>가 하고 있었기 때문이다. 상태 머신이 성공했다는 것과 Publisher가 켜졌다는 건 별개다. 오버라이딩할 때 부모 호출을 빼먹으면 이렇게 조용히 망가진다.</p>
<h2>정리</h2>
<ol>
<li>Lifecycle 노드는 unconfigured, inactive, active, finalized 4가지 상태와 configure, activate, deactivate, cleanup, shutdown 전이로 노드가 켜지고 꺼지는 순서를 관리한다.</li>
<li>configure(자원 준비)와 activate(기능 활성화)를 분리해서, 모든 노드를 준비시킨 뒤 원하는 순서대로 동작을 시작할 수 있다.</li>
<li><code>LifecycleNode</code>는 <code>Node</code>에 관리용 서비스와 상태 머신을 얹은 클래스이고, 오버라이딩한 전이 콜백에서 <code>super()</code>를 빼먹으면 상태는 바뀌어도 Publisher는 켜지지 않는다.</li>
</ol>